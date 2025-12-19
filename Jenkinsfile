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
                script {
                    docker.build("flask-login-app")
                }
            }
        }

        stage('Run Container') {
            steps {
                script {
                    sh '''
                    docker rm -f flask-app || true
                    docker run -d -p 5000:5000 --name flask-app flask-login-app
                    '''
                }
            }
        }
    }
}
