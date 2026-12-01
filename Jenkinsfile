
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checkout successful'
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building the application...'
                bat 'dir'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'

                bat '"C:/Users/darsh/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" build -t pavithra1620/demobook:latest .'
            }
        }

        stage('Push Docker Image') {
            steps {
                echo 'Pushing Docker image...'

                bat '"C:/Users/darsh/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" push pavithra1620/demobook:latest'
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
