
pipeline {
    agent any

    environment {
        DOCKER_CONFIG = '/var/jenkins_home/.docker'

        REGISTRY_PUSH = 'host.docker.internal:5000'
        REGISTRY_K8S  = '10.98.250.169:80'

        BACKEND_IMAGE  = 'taskflow-ci-backend'
        FRONTEND_IMAGE = 'taskflow-ci-frontend'

        K8S_NAMESPACE = 'taskflow'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code checked out successfully.'
            }
        }

        stage('Check Tools') {
            steps {
                sh '''
                    set -e

                    echo "Checking installed tools..."

                    git --version
                    docker --version
                    docker compose version
                    kubectl version --client
                    trivy --version
                '''
            }
        }

        stage('Validate and Build') {
            steps {
                sh '''
                    set -e

                    echo "Creating temporary environment file..."

                    cat > .env <<'EOF'
POSTGRES_DB=taskflow
POSTGRES_USER=taskflow
POSTGRES_PASSWORD=taskflow_local_password
EOF

                    echo "Validating Docker Compose configuration..."

                    docker --config "$DOCKER_CONFIG" compose config --quiet

                    echo "Building Backend and Frontend images..."

                    docker --config "$DOCKER_CONFIG" compose build backend frontend

                    echo "Build completed successfully."
                '''
            }

            post {
                always {
                    sh 'rm -f .env'
                }
            }
        }

        stage('Security Scan') {
            steps {
                sh '''
                    set -e

                    echo "Scanning Backend image..."

                    trivy image \
                        --severity HIGH,CRITICAL \
                        --exit-code 0 \
                        "$BACKEND_IMAGE:latest"

                    echo "Scanning Frontend image..."

                    trivy image \
                        --severity HIGH,CRITICAL \
                        --exit-code 0 \
                        "$FRONTEND_IMAGE:latest"

                    echo "Security scans completed."
                '''
            }
        }

        stage('Push Images') {
            steps {
                sh '''
                    set -e

                    echo "Tagging Backend image..."

                    docker tag \
                        "$BACKEND_IMAGE:latest" \
                        "$REGISTRY_PUSH/taskflow-backend:$BUILD_NUMBER"

                    echo "Tagging Frontend image..."

                    docker tag \
                        "$FRONTEND_IMAGE:latest" \
                        "$REGISTRY_PUSH/taskflow-frontend:$BUILD_NUMBER"

                    echo "Pushing Backend image..."

                    docker push \
                        "$REGISTRY_PUSH/taskflow-backend:$BUILD_NUMBER"

                    echo "Pushing Frontend image..."

                    docker push \
                        "$REGISTRY_PUSH/taskflow-frontend:$BUILD_NUMBER"

                    echo "Images pushed successfully."
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'taskflow-kubeconfig',
                        variable: 'KUBECONFIG_FILE'
                    )
                ]) {
                    sh '''
                        set -e

                        export KUBECONFIG="$KUBECONFIG_FILE"

                        echo "Checking Kubernetes connection..."

                        kubectl cluster-info

                        echo "Updating Backend deployment..."

                        kubectl set image \
                            deployment/taskflow-backend \
                            "*=$REGISTRY_K8S/taskflow-backend:$BUILD_NUMBER" \
                            -n "$K8S_NAMESPACE"

                        echo "Updating Frontend deployment..."

                        kubectl set image \
                            deployment/taskflow-frontend \
                            "*=$REGISTRY_K8S/taskflow-frontend:$BUILD_NUMBER" \
                            -n "$K8S_NAMESPACE"

                        echo "Waiting for Backend rollout..."

                        kubectl rollout status \
                            deployment/taskflow-backend \
                            -n "$K8S_NAMESPACE" \
                            --timeout=180s

                        echo "Waiting for Frontend rollout..."

                        kubectl rollout status \
                            deployment/taskflow-frontend \
                            -n "$K8S_NAMESPACE" \
                            --timeout=180s

                        echo "Checking deployed resources..."

                        kubectl get pods -n "$K8S_NAMESPACE"
                        kubectl get services -n "$K8S_NAMESPACE"

                        echo "Deployment completed successfully."
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'TaskFlow CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'TaskFlow CI/CD Pipeline failed. Check the failed stage logs.'
        }

        always {
            echo "Build Number: ${BUILD_NUMBER}"
            echo "Build Result: ${currentBuild.currentResult}"
        }
    }
}
