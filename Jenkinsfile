
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t vanshikajain-058-website:latest .'
            }
        }

        stage('Deploy Website') {
            steps {
                sh '''
                    docker rm -f vanshikajain-058-container || true

                    docker run -d \
                    --name vanshikajain-058-container \
                    --restart unless-stopped \
                    -p 80:80 \
                    vanshikajain-058-website:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                sh 'curl -f http://localhost/'
            }
        }
    }

    post {
        success {
            echo 'Website deployed successfully!'
        }

        failure {
            echo 'Deployment failed. Check Console Output.'
        }
    }
}
