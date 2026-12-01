
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
        timestamps()
    }

    environment {
        DOCKER_CONFIG = '/var/jenkins_home/.docker'
        REGISTRY_PUSH = 'host.docker.internal:5000'
        REGISTRY_K8S = '10.98.250.169:80'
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
                    docker --config "$DOCKER_CONFIG" compose version
                    kubectl version --client
                    trivy --version
                '''
            }
        }

        stage('Build Images') {
            steps {
                sh '''
                    set -eu
                    docker --config "$DOCKER_CONFIG" compose build backend frontend
                '''
            }
        }

        stage('Security Scan') {
            steps {
                sh '''
                    echo "Scanning Backend Image..."

                    trivy image \
                        --severity HIGH,CRITICAL \
                        --ignore-unfixed \
                        ${BACKEND_IMAGE:-taskflow-cloud-native-platform-backend}:latest || true

                    echo "Scanning Frontend Image..."

                    trivy image \
                        --severity HIGH,CRITICAL \
                        --ignore-unfixed \
                        ${FRONTEND_IMAGE:-taskflow-cloud-native-platform-frontend}:latest || true

                    echo "Security Scan completed. Continuing pipeline..."
                '''
            }
        }

        stage('Push Images to Local Registry') {
            steps {
                sh '''
                    set -eu

                    docker tag taskflow-cloud-native-platform-backend:latest \
                        ${REGISTRY_PUSH}/taskflow-backend:${BUILD_NUMBER}

                    docker tag taskflow-cloud-native-platform-frontend:latest \
                        ${REGISTRY_PUSH}/taskflow-frontend:${BUILD_NUMBER}

                    docker push ${REGISTRY_PUSH}/taskflow-backend:${BUILD_NUMBER}
                    docker push ${REGISTRY_PUSH}/taskflow-frontend:${BUILD_NUMBER}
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

                        echo "Deploying Backend..."

                        kubectl set image deployment/taskflow-backend \
                            "*=${REGISTRY_K8S}/taskflow-backend:${BUILD_NUMBER}" \
                            -n taskflow

                        echo "Deploying Frontend..."

                        kubectl set image deployment/taskflow-frontend \
                            "*=${REGISTRY_K8S}/taskflow-frontend:${BUILD_NUMBER}" \
                            -n taskflow

                        echo "Waiting for deployments..."

                        kubectl rollout status deployment/taskflow-backend \
                            -n taskflow --timeout=180s

                        kubectl rollout status deployment/taskflow-frontend \
                            -n taskflow --timeout=180s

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
            echo 'TaskFlow pipeline failed. Check Console Output.'
        }
    }
}
