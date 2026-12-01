pipeline {
    agent any
    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '658469473117'
        ECR_REPOSITORY = 'project4'
        ECR_REGISTRY = '658469473117.dkr.ecr.ap-south-1.amazonaws.com'
        IMAGE_NAME = '658469473117.dkr.ecr.ap-south-1.amazonaws.com/project4'
        EKS_CLUSTER = 'complaintbox-eks'
        IMAGE_TAG = "build-${BUILD_NUMBER}"
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Semgrep SAST') {
            steps {
                sh '''
                    docker run --rm \
                      -v "$WORKSPACE:/src" \
                      semgrep/semgrep \
                      semgrep scan --config auto \
                      --json --output /src/semgrep-report.json /src || true
                '''
            }
        }
        stage('Trivy Filesystem Scan') {
            steps {
                sh '''
                    docker run --rm \
                      -v "$WORKSPACE:/src" \
                      aquasec/trivy:latest \
                      fs --format json \
                      --output /src/trivy-fs-report.json /src || true
                '''
            }
        }
        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                      -f project4/Dockerfile \
                      -t $IMAGE_NAME:$IMAGE_TAG \
                      -t $IMAGE_NAME:latest \
                      project4
                '''
            }
        }
        stage('Trivy Image Scan') {
            steps {
                sh '''
                    docker run --rm \
                      -v /var/run/docker.sock:/var/run/docker.sock \
                      -v /root/.cache:/root/.cache \
                      aquasec/trivy:latest \
                      image --format json \
                      --output "$WORKSPACE/trivy-image-report.json" \
                      $IMAGE_NAME:$IMAGE_TAG || true
                '''
            }
        }
        stage('ECR Push') {
            steps {
                sh '''
                    aws ecr describe-repositories \
                      --repository-names $ECR_REPOSITORY \
                      --region $AWS_REGION >/dev/null 2>&1 || \
                    aws ecr create-repository \
                      --repository-name $ECR_REPOSITORY \
                      --region $AWS_REGION
                    aws ecr get-login-password --region $AWS_REGION |
                    docker login --username AWS --password-stdin $ECR_REGISTRY
                    docker push $IMAGE_NAME:$IMAGE_TAG
                    docker push $IMAGE_NAME:latest
                '''
            }
        }
        stage('EKS Authentication') {
            steps {
                sh '''
                    aws eks update-kubeconfig \
                      --region $AWS_REGION \
                      --name $EKS_CLUSTER
                    kubectl apply -f argocd/application.yaml
                '''
            }
        }
        stage('GitOps Image Update') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'github-credentials',
                    usernameVariable: 'GIT_USERNAME',
                    passwordVariable: 'GIT_PASSWORD'
                )]) {
                    sh '''
                        git config user.name "Jenkins"
                        git config user.email "jenkins@example.com"
                        sed -i "s|image: $IMAGE_NAME:.*|image: $IMAGE_NAME:$IMAGE_TAG|" k8s/deployment.yaml
                        git add k8s/deployment.yaml
                        git commit -m "Deploy Project4 $IMAGE_TAG" || true
                        cat > "$WORKSPACE/git-askpass.sh" <<'EOF'
#!/bin/sh
case "$1" in
  *Username*) echo "$GIT_USERNAME" ;;
  *Password*) echo "$GIT_PASSWORD" ;;
esac
EOF
                        chmod +x "$WORKSPACE/git-askpass.sh"
                        GIT_ASKPASS="$WORKSPACE/git-askpass.sh" \
                        GIT_TERMINAL_PROMPT=0 \
                        git push https://github.com/Zree77/project4.git HEAD:main
                        rm -f "$WORKSPACE/git-askpass.sh"
                    '''
                }
            }
        }
        stage('Deployment Verification') {
            steps {
                sh '''
                    kubectl rollout status deployment/project4 \
                      -n project4 --timeout=600s
                    kubectl get pods -n project4
                    kubectl get svc -n project4
                '''
            }
        }
        stage('OWASP ZAP DAST') {
            steps {
                sh '''
                    mkdir -p zap-reports
                    kubectl port-forward \
                      -n project4 \
                      svc/project4-service \
                      8000:80 \
                      --address 127.0.0.1 \
                      > "$WORKSPACE/port-forward.log" 2>&1 &
                    PF_PID=$!
                    trap 'kill $PF_PID 2>/dev/null || true' EXIT
                    for i in $(seq 1 60); do
                        if curl -fsS http://127.0.0.1:8000/index >/dev/null 2>&1; then
                            break
                        fi
                        sleep 3
                    done
                    curl -f http://127.0.0.1:8000/index >/dev/null
                    docker run --rm \
                        --user root \
                        --network host \
                        -v "$WORKSPACE/zap-reports:/zap/wrk/:rw" \
                        ghcr.io/zaproxy/zaproxy:stable \
                        zap-baseline.py \
                        -t http://127.0.0.1:8000/index \
                        -J zap-report.json \
                        -r zap-report.html \
                        -I || true
                '''
            }
        }
    }
    post {
        always {
            archiveArtifacts artifacts: '''
                semgrep-report.json,
                trivy-fs-report.json,
                trivy-image-report.json,
                zap-reports/**,
                port-forward.log
            ''', allowEmptyArchive: true
            sh '''
                docker image prune -f || true
            '''
        }
        success {
            echo 'Project4 DevSecOps pipeline completed successfully.'
        }
        failure {
            echo 'Project4 DevSecOps pipeline failed. Check the failed stage.'
        }
    }
}

