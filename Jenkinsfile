pipeline {
    agent any
    environment {
        IMAGE = 'clitues2604/URL_SHORTNER'   // your DockerHub repo
        PORT = '5000'
    }

    stages {
        stage('Test') {
            agent {
                docker {
                    image 'python:3.10'
                    args '-u root'
                }
            }
            steps {
                sh '''
                    pip install -r requirements.txt
                    pytest || exit 1
                '''
            }
        }

        stage('Build & Push Docker Image') {
            steps {
                script {
                    docker.build("${IMAGE}:latest")
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-creds') {
                        docker.image("${IMAGE}:latest").push()
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f url_jendoc || true
                    docker run -d --name url_jendoc -p ${PORT}:${PORT} ${IMAGE}:latest
                '''
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished.'
        }
        failure {
            echo 'Pipeline failed '
        }
        success {
            echo 'Application successfully deployed! '
        }
    }
}
