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