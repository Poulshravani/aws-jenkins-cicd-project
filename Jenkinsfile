pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t aws-jenkins-app:${BUILD_NUMBER} .'
                sh 'docker tag aws-jenkins-app:${BUILD_NUMBER} aws-jenkins-app:latest'
            }
        }
    }
}
