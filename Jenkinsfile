     pipeline {
     agent any
     environment {
        IMAGE = 'clitues2604/url-jendoc'      // DockerHub Username
        PORT = '5000'   }
    stages {
        stage('Test') {  agent {
                docker {
                    image 'python:3.10'
                    args '--user root'      }}
            steps {  sh '''
                    pip install -r requirements.txt
                    pip install pytest
                    pytest || exit 1 '''} }
        stage('Build & Push Image') {
            steps {
                script {
                    docker.build("${IMAGE}:latest")
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-creds') {
                   docker.image("${IMAGE}:latest").push() }}}}
        stage('Deploy') {
            steps {  sh '''
                    docker rm -f url_jendoc || true
                    docker run -d --name url_jendoc -p ${PORT}:${PORT} ${IMAGE}:latest '''}} }
    post {
        always {
            echo 'Pipeline finished.'  }
        failure {
            echo 'Pipeline failed.'
        }
        success {
            echo 'Application successfully deployed!' }}}
