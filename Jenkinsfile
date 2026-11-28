
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
        timestamps()
    }

    environment {
        COMPOSE_PROJECT_NAME = 'taskflow-cloud-native-platform'
        DOCKER_CONFIG = '/var/jenkins_home/.docker'

        REGISTRY_PUSH = 'host.docker.internal:5000'
        REGISTRY_K8S = '10.98.250.169:80'

        BACKEND_IMAGE = 'taskflow-cloud-native-platform-backend'
        FRONTEND_IMAGE = 'taskflow-cloud-native-platform-frontend'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Tools') {
            steps {
                sh '''
                    set -eu
                    git --version
                    docker --version
                    docker compose version
                    kubectl version --client
                    trivy --version
                '''
            }
        }

        stage('Build Images') {
            steps {
                sh '''
                    set -eu

                    cat > .env <<'ENVEOF'
POSTGRES_DB=taskflow_db
POSTGRES_USER=taskflow_user
POSTGRES_PASSWORD=ci_build_only_placeholder
DATABASE_URL=postgresql+psycopg://taskflow_user:ci_build_only_placeholder@database:5432/taskflow_db
SECRET_KEY=ci_build_only_placeholder_secret_key
ENVEOF

                    trap 'rm -f .env' EXIT

                    docker compose config --quiet
                    docker compose build backend frontend
                '''
            }
        }

        stage('Security Scan') {
            steps {
                sh '''
                    set -eu

                    trivy image \
                        --severity HIGH,CRITICAL \
                        --ignore-unfixed \
                        --exit-code 1 \
                        ${BACKEND_IMAGE}:latest

                    trivy image \
                        --severity HIGH,CRITICAL \
                        --ignore-unfixed \
                        --exit-code 1 \
                        ${FRONTEND_IMAGE}:latest
                '''
            }
        }

        stage('Push Images') {
            steps {
                sh '''
                    set -eu

                    docker tag ${BACKEND_IMAGE}:latest \
                        ${REGISTRY_PUSH}/taskflow-backend:${BUILD_NUMBER}

                    docker tag ${FRONTEND_IMAGE}:latest \
                        ${REGISTRY_PUSH}/taskflow-frontend:${BUILD_NUMBER}

                    docker push \
                        ${REGISTRY_PUSH}/taskflow-backend:${BUILD_NUMBER}

                    docker push \
                        ${REGISTRY_PUSH}/taskflow-frontend:${BUILD_NUMBER}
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
                        set -eu

                        export KUBECONFIG="$KUBECONFIG_FILE"

                        echo "Deploying TaskFlow Backend..."

                        kubectl set image deployment/taskflow-backend \
                            "*=${REGISTRY_K8S}/taskflow-backend:${BUILD_NUMBER}" \
                            -n taskflow

                        echo "Deploying TaskFlow Frontend..."

                        kubectl set image deployment/taskflow-frontend \
                            "*=${REGISTRY_K8S}/taskflow-frontend:${BUILD_NUMBER}" \
                            -n taskflow

                        echo "Waiting for deployments..."

                        if ! kubectl rollout status deployment/taskflow-backend \
                            -n taskflow --timeout=180s; then

                            echo "Backend deployment failed. Rolling back..."

                            kubectl rollout undo deployment/taskflow-backend \
                                -n taskflow

                            kubectl rollout undo deployment/taskflow-frontend \
                                -n taskflow

                            exit 1
                        fi

                        if ! kubectl rollout status deployment/taskflow-frontend \
                            -n taskflow --timeout=180s; then

                            echo "Frontend deployment failed. Rolling back..."

                            kubectl rollout undo deployment/taskflow-backend \
                                -n taskflow

                            kubectl rollout undo deployment/taskflow-frontend \
                                -n taskflow

                            exit 1
                        fi

                        echo "Deployment completed successfully!"

                        kubectl get deployments -n taskflow
                        kubectl get pods -n taskflow
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'TaskFlow CI/CD completed successfully!'
        }

        failure {
            echo 'TaskFlow pipeline failed. Check the failed stage in Console Output.'
        }

        always {
            sh 'rm -f .env || true'
        }
    }
}
