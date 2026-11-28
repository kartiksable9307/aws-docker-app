pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t myapp:latest .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker rm -f myapp-container || true
                    docker run -d --name myapp-container \
                      -p 8082:80 myapp:latest
                '''
            }
        }
    }
}
