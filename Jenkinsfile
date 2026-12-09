pipeline {

    agent any

    stages {

        stage('GitHub Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/Manas0667/docker-jenkins-deployment.git'
            }
        }

        stage('Docker Image Building') {
            steps {
                sh 'docker build -t my-webapp:latest .'
            }
        }

        stage('Stop Existing Container') {
            steps {
                sh 'docker rm -f my-webapp || true'
            }
        }

        stage('Container Execution') {
            steps {
                sh 'docker run -d --name my-webapp -p 8082:80 my-webapp:latest'
            }
        }

        stage('Deployment Verification') {
            steps {
                sh 'sleep 5'
                sh 'curl -f http://localhost:8082'
            }
        }
    }
}
