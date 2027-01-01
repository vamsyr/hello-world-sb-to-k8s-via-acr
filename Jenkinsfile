pipeline {
    agent any
    
    environment {
            PATH = "/usr/local/bin:${env.PATH}"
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
        
        stage('Check Docker') {
            steps {
        		sh 'docker --version'
        		sh 'docker info'
    		}
        }
        
        stage('Docker build') {
            steps {
        		sh 'docker build -t hello-world-sb-to-k8s-via-acr:latest .'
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
                        echo "$ACR_PASSWORD" | docker login mycontainerregstry.azurecr.io \
                            --username "$ACR_USERNAME" \
                            --password-stdin

                        docker tag hello-world-sb-to-k8s-via-acr:latest \
                            mycontainerregstry.azurecr.io/hello-world-sb-to-k8s-via-acr:latest

                        docker push mycontainerregstry.azurecr.io/hello-world-sb-to-k8s-via-acr:latest

                        docker logout mycontainerregstry.azurecr.io
                    '''
                }
            }
        }
    
    }

    post {
        success {
            echo 'Spring Boot build and tests completed successfully!'
        }
        failure {
            echo 'Build failed. Please check the console output.'
        }
    }
}