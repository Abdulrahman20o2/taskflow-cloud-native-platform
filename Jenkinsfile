
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
        timestamps()
    }

    environment {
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
                    git --version
                    docker --version
                    docker compose version
                    kubectl version --client
                '''
            }
        }

        stage('Build Images') {
            steps {
                sh 'docker compose build backend frontend'
            }
        }

        stage('Push Images to Local Registry') {
            steps {
                sh '''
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
                    file(credentialsId: 'taskflow-kubeconfig',
                         variable: 'KUBECONFIG_FILE')
                ]) {
                    sh '''
                        export KUBECONFIG="$KUBECONFIG_FILE"

                        kubectl set image deployment/taskflow-backend \
                            "*=${REGISTRY_K8S}/taskflow-backend:${BUILD_NUMBER}" \
                            -n taskflow

                        kubectl set image deployment/taskflow-frontend \
                            "*=${REGISTRY_K8S}/taskflow-frontend:${BUILD_NUMBER}" \
                            -n taskflow

                        kubectl rollout status deployment/taskflow-backend \
                            -n taskflow --timeout=180s

                        kubectl rollout status deployment/taskflow-frontend \
                            -n taskflow --timeout=180s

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
