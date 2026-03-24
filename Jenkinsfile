pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'docker build -t simple-node-app:latest .'
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker rm -f my-running-app || true'
                sh 'docker run -d -p 4000:3000 --name my-running-app --network cicd-net simple-node-app:latest'
            }
        }
    }
}
