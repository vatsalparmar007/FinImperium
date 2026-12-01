// FinImperium CI/CD pipeline (part of the ZeroDown project).
//   CI (every branch and pull request, on the build agent):
//     Prepare -> Lint -> Build image -> Security scan (Trivy) -> Push to ECR (main only)
//   CD (main only, when the app server is running):
//     Deploy to staging -> Staging tests -> Approve production (a person clicks) -> Deploy to production
//     -> Update live link (the same image on AWS Lambda)
// Every image is tagged with the git commit SHA. ECR tags are immutable, so a SHA always
// means exactly one build. Deploys are blue-green with automatic rollback (ZeroDown deploy.sh).
//
// The pipeline has no global agent: the approval step waits without holding the build agent.

// Shell function used by the deploy stages: sends one deploy to the app server through SSM Run
// Command (document zerodown-deploy; no SSH) and prints the server's output.
// Usage inside sh: zd_deploy <prod|staging> <image-tag>
def DEPLOY_FN = '''
  option=none
  if [ "$SMOKE_TEST_WITHOUT_SECRETS" = true ]; then option=--allow-missing-secrets; fi
  params=$(printf '{"Environment":["%s"],"Action":["%s"],"Option":["%s"]}' "$1" "$2" "$option")
  cid=$(aws ssm send-command --region "$AWS_REGION" --instance-ids "$APP_ID" \\
    --document-name "$DEPLOY_DOC" --parameters "$params" --comment "jenkins $BUILD_TAG" \\
    --query Command.CommandId --output text)
  echo "SSM command $cid sent to $APP_ID"
  status=Pending
  for i in $(seq 1 120); do
    sleep 5
    status=$(aws ssm get-command-invocation --region "$AWS_REGION" --command-id "$cid" \\
      --instance-id "$APP_ID" --query Status --output text 2>/dev/null || echo Pending)
    case "$status" in Pending|InProgress|Delayed) ;; *) break ;; esac
  done
  aws ssm get-command-invocation --region "$AWS_REGION" --command-id "$cid" --instance-id "$APP_ID" \\
    --query '[StandardOutputContent,StandardErrorContent]' --output text
  echo "Deploy result: $status"
  [ "$status" = Success ]
'''

pipeline {
  agent none

  options {
    timestamps()
    timeout(time: 90, unit: 'MINUTES')   // whole run, including up to 60 minutes waiting for approval
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '20'))
  }

  parameters {
    // Only for testing the pipeline before the app's secrets are in SSM. Never needed afterwards.
    booleanParam(name: 'SMOKE_TEST_WITHOUT_SECRETS', defaultValue: false,
      description: 'Deploy even if DATABASE_URL / CLERK_SECRET_KEY are missing in SSM (test only)')
  }

  environment {
    AWS_REGION   = 'ap-south-1'
    ECR_REGISTRY = '770385968146.dkr.ecr.ap-south-1.amazonaws.com'
    ECR_REPO     = 'finimperium'
    APP_SERVER   = 'zerodown-app'      // Name tag of the app server
    DEPLOY_DOC   = 'zerodown-deploy'   // the only SSM command the CI role may send to it
  }

  stages {
    stage('CI') {
      agent { label 'docker' }
      options { timeout(time: 30, unit: 'MINUTES') }
      stages {
        stage('Prepare') {
          steps {
            script {
              env.GIT_SHA    = sh(script: 'git rev-parse --short=7 HEAD', returnStdout: true).trim()
              env.IMAGE      = "${env.ECR_REGISTRY}/${env.ECR_REPO}:${env.GIT_SHA}"
              env.BUILD_TIME = sh(script: 'date -u +%Y-%m-%dT%H:%M:%SZ', returnStdout: true).trim()
              currentBuild.displayName = "#${env.BUILD_NUMBER} ${env.GIT_SHA}"
            }
          }
        }

        stage('Lint') {
          steps {
            // The agent has no Node.js; lint runs in a throwaway Node container that matches the
            // Dockerfile's base image. --user keeps files in the workspace owned by the jenkins user.
            sh '''
              mkdir -p "$HOME/.npm"
              docker run --rm --user "$(id -u):$(id -g)" \
                -e HOME=/tmp -e npm_config_cache=/tmp/.npm -e CI=true \
                -v "$HOME/.npm:/tmp/.npm" -v "$WORKSPACE:/app" -w /app \
                node:22-alpine sh -c "npm ci --ignore-scripts --no-audit --no-fund && npm run lint"
            '''
          }
        }

        stage('Build image') {
          steps {
            // The Clerk publishable key is public (it ends up in the browser bundle), but Next.js needs
            // it at build time. It is kept in Jenkins credentials so it is not hard-coded in the repo.
            withCredentials([string(credentialsId: 'clerk-publishable-key', variable: 'CLERK_PK')]) {
              sh '''
                docker build \
                  --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="$CLERK_PK" \
                  --build-arg GIT_SHA="$GIT_SHA" \
                  --build-arg BUILD_TIME="$BUILD_TIME" \
                  -t "$IMAGE" .
              '''
            }
            sh 'docker image ls "$IMAGE" --format "Built {{.Repository}}:{{.Tag}} ({{.Size}})"'
          }
        }

        stage('Security scan') {
          environment {
            // Trivy 0.76.2, pinned by digest. In March 2026 Trivy's release accounts were compromised and
            // malicious images were published under real version tags and "latest", so the scanner is
            // never run by a tag that can move.
            TRIVY_IMAGE = 'aquasec/trivy:0.76.2@sha256:8f6bb947dbc528902e11f2f5be52f7b519f6a39d5d148f41166f2040499768fb'
          }
          steps {
            // The image is handed to the scanner as a file, so the scanner never gets access to the
            // Docker daemon (the compromised versions stole secrets from hosts that mounted docker.sock).
            // Exceptions, each with a reason, go in .trivyignore in the repo root.
            sh '''
              mkdir -p "$HOME/.cache/trivy" reports
              docker save "$IMAGE" -o image.tar
              trivy() {
                docker run --rm --user "$(id -u):$(id -g)" --cap-drop ALL --security-opt no-new-privileges \
                  -e TRIVY_CACHE_DIR=/cache -v "$HOME/.cache/trivy:/cache" \
                  -v "$WORKSPACE:/work" -w /work "$TRIVY_IMAGE" "$@"
              }
              # Report: HIGH and CRITICAL vulnerabilities that already have a fixed version.
              trivy image --input image.tar --scanners vuln --ignore-unfixed --severity HIGH,CRITICAL \
                --format table --output reports/trivy-report.txt
              cat reports/trivy-report.txt
              # Gate: any CRITICAL vulnerability with a fix available fails the build.
              trivy image --input image.tar --scanners vuln --ignore-unfixed --severity CRITICAL \
                --skip-db-update --exit-code 1 --quiet
            '''
          }
          post {
            always {
              archiveArtifacts artifacts: 'reports/trivy-report.txt', allowEmptyArchive: true
              sh 'rm -f image.tar'
            }
          }
        }

        stage('Push to ECR') {
          when { branch 'main' }
          steps {
            // The agent's IAM role (zerodown-ci-role) allows ECR login and push to this one repository.
            sh '''
              aws ecr get-login-password --region "$AWS_REGION" \
                | docker login --username AWS --password-stdin "$ECR_REGISTRY"
              if aws ecr describe-images --region "$AWS_REGION" --repository-name "$ECR_REPO" \
                   --image-ids imageTag="$GIT_SHA" >/dev/null 2>&1; then
                echo "Image $GIT_SHA is already in ECR (tags are immutable), skipping push."
              else
                docker push "$IMAGE"
              fi
            '''
          }
        }
      }
      post {
        always {
          // Keep the agent's disk small: remove this build's image, dangling layers and the workspace.
          sh '''
            docker logout "$ECR_REGISTRY" >/dev/null 2>&1 || true
            docker image rm "$IMAGE" >/dev/null 2>&1 || true
            docker image prune -f >/dev/null 2>&1 || true
          '''
          cleanWs()
        }
      }
    }

    stage('Find app server') {
      when { beforeAgent true; branch 'main' }
      agent { label 'docker' }
      steps {
        script {
          // The app server only runs while someone is working (it is stopped to save money).
          // If it is off, the image is still in ECR and can be deployed later by re-running this build.
          env.APP_ID = sh(returnStdout: true, script: '''
            aws ec2 describe-instances --region "$AWS_REGION" \
              --filters "Name=tag:Name,Values=$APP_SERVER" "Name=instance-state-name,Values=running" \
              --query 'Reservations[0].Instances[0].InstanceId' --output text
          ''').trim()
          if (env.APP_ID == 'None' || env.APP_ID == '') {
            env.APP_ID = ''
            echo "App server is not running: image ${env.GIT_SHA} is in ECR, deploy skipped."
          } else {
            env.APP_IP = sh(returnStdout: true, script: '''
              aws ec2 describe-instances --region "$AWS_REGION" --instance-ids "$APP_ID" \
                --query 'Reservations[0].Instances[0].PrivateIpAddress' --output text
            ''').trim()
            echo "App server ${env.APP_ID} (${env.APP_IP})"
          }
        }
      }
    }

    stage('Deploy to staging') {
      when { beforeAgent true; allOf { branch 'main'; expression { env.APP_ID } } }
      agent { label 'docker' }
      steps {
        sh 'zd_deploy() { ' + DEPLOY_FN + ' }; zd_deploy staging "$GIT_SHA"'
      }
    }

    stage('Staging tests') {
      when { beforeAgent true; allOf { branch 'main'; expression { env.APP_ID } } }
      agent { label 'docker' }
      steps {
        // Port 8080 on the app server is staging; its security group lets this agent in.
        sh '''
          base="http://$APP_IP:8080"
          v=$(curl -fsS --max-time 10 "$base/api/health" | sed -n 's/.*"version":"\\([0-9a-f]*\\)".*/\\1/p')
          echo "Staging reports version: $v"
          [ "$v" = "$GIT_SHA" ] || { echo "Expected $GIT_SHA"; exit 1; }
          for path in / /sign-in /nginx-health; do
            code=$(curl -s -o /dev/null -w '%{http_code}' --max-time 15 "$base$path")
            echo "GET $path -> $code"
            case "$code" in 2*|3*) ;; *) echo "Staging test failed on $path"; exit 1 ;; esac
          done
        '''
      }
    }

    stage('Approve production') {
      when { beforeAgent true; allOf { branch 'main'; expression { env.APP_ID } } }
      // No agent: waiting for a person does not block the build agent.
      options { timeout(time: 60, unit: 'MINUTES') }
      steps {
        input message: "Deploy ${env.GIT_SHA} to production? (staging passed)", ok: 'Deploy to production',
              submitter: 'admin'
      }
    }

    stage('Deploy to production') {
      when { beforeAgent true; allOf { branch 'main'; expression { env.APP_ID } } }
      agent { label 'docker' }
      steps {
        // If the new version fails its health check, deploy.sh removes it and production keeps the
        // old version (automatic rollback); this stage then fails so the build shows red.
        sh 'zd_deploy() { ' + DEPLOY_FN + ' }; zd_deploy prod "$GIT_SHA"'
        sh '''
          v=$(curl -fsS --max-time 10 "http://$APP_IP/api/health" | sed -n 's/.*"version":"\\([0-9a-f]*\\)".*/\\1/p')
          echo "Production reports version: $v"
          [ "$v" = "$GIT_SHA" ]
        '''
      }
    }

    stage('Update live link') {
      when { beforeAgent true; allOf { branch 'main'; expression { env.APP_ID } } }
      agent { label 'docker' }
      steps {
        // The public link runs the same image on AWS Lambda. Its URL serves the alias "live":
        // publish the new image as a version, move the alias (one atomic switch), check the version,
        // and move the alias back if the check fails.
        sh '''
          fn=zerodown-web
          prev=$(aws lambda get-alias --region "$AWS_REGION" --function-name "$fn" --name live \
            --query FunctionVersion --output text)
          aws lambda update-function-code --region "$AWS_REGION" --function-name "$fn" --image-uri "$IMAGE" >/dev/null
          aws lambda wait function-updated-v2 --region "$AWS_REGION" --function-name "$fn"
          ver=$(aws lambda publish-version --region "$AWS_REGION" --function-name "$fn" \
            --description "$GIT_SHA (Jenkins $BUILD_TAG)" --query Version --output text)
          aws lambda update-alias --region "$AWS_REGION" --function-name "$fn" --name live --function-version "$ver" >/dev/null
          url=$(aws lambda get-function-url-config --region "$AWS_REGION" --function-name "$fn" --qualifier live \
            --query FunctionUrl --output text)
          v=""
          for i in 1 2 3 4 5 6; do
            v=$(curl -fsS --max-time 30 "${url}api/health" | sed -n 's/.*"version":"\\([0-9a-f]*\\)".*/\\1/p' || true)
            [ "$v" = "$GIT_SHA" ] && break
            sleep 5
          done
          if [ "$v" != "$GIT_SHA" ]; then
            aws lambda update-alias --region "$AWS_REGION" --function-name "$fn" --name live --function-version "$prev" >/dev/null
            echo "Live link did not serve $GIT_SHA; alias moved back to version $prev"
            exit 1
          fi
          echo "Live link serves $GIT_SHA (Lambda version $ver): $url"
        '''
      }
    }
  }
}
