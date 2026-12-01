pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'pavithra1620/demobook'
        DOCKER_CREDENTIALS = 'dockerhub-credentials'
        DOCKER_CMD = 'C:/Users/darsh/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/pavip5720-cloud/bbb.git'
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building the application...'
                bat '"C:/Users/darsh/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" build -t pavithra1620/demobook:latest .'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %DOCKER_IMAGE%:latest .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat 'docker login -u %DOCKER_USER% -p %DOCKER_PASS%'
                    bat 'docker push %DOCKER_IMAGE%:latest'
                    bat 'docker logout'
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
