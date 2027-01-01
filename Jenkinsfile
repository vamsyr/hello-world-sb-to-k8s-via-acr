
pipeline {
    agent any

    environment {
        PATH = "/usr/local/bin:${env.PATH}"
        ACR_LOGIN_SERVER = "mycontainerregstry.azurecr.io"
        IMAGE_NAME = "hello-world-sb-to-k8s-via-acr"
        IMAGE_TAG = "latest"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                sh './mvnw clean verify'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build --platform linux/amd64 \
                        -t ${IMAGE_NAME}:${IMAGE_TAG} .
                '''
            }
        }

        stage('Push Docker Image to ACR') {
            steps {
                withCredentials([
                    string(credentialsId: 'AZURE_CLIENT_ID',
                           variable: 'ACR_USERNAME'),
                    string(credentialsId: 'AZURE_CLIENT_SECRET',
                           variable: 'ACR_PASSWORD')
                ]) {
                    sh '''
                        echo "$ACR_PASSWORD" | docker login ${ACR_LOGIN_SERVER} \
                            --username "$ACR_USERNAME" \
                            --password-stdin

                        docker tag ${IMAGE_NAME}:${IMAGE_TAG} \
                            ${ACR_LOGIN_SERVER}/${IMAGE_NAME}:${IMAGE_TAG}

                        docker push \
                            ${ACR_LOGIN_SERVER}/${IMAGE_NAME}:${IMAGE_TAG}

                        docker logout ${ACR_LOGIN_SERVER}
                    '''
                }
            }
        }

        stage('Deploy to AKS') {
            steps {
                withCredentials([
                    file(credentialsId: 'AKS_KUBECONFIG',
                         variable: 'KUBECONFIG_FILE')
                ]) {
                    sh '''
                        export KUBECONFIG="$KUBECONFIG_FILE"

                        kubectl apply -f k8s/deployment.yaml
                        kubectl apply -f k8s/service.yaml

                        kubectl rollout status deployment/hello-world-sb \
                            --timeout=180s

                        kubectl get pods
                        kubectl get services
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Please check the console output.'
        }
    }
}
