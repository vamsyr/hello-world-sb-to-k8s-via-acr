pipeline {
    agent any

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