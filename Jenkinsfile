pipeline {
    agent any
    environment {
        IMAGE = 'anwesha811devops/sap-devops-app:v1'
    }
    stages {
        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %IMAGE% .'
            }
        }
        stage('Deploy Locally') {
            steps {
                bat 'docker stop sap-app || echo sap-app not running'
                bat 'docker rm sap-app || echo sap-app not found'
                bat 'docker run -d -p 8081:80 --name sap-app %IMAGE%'
            }
        }
    }
}