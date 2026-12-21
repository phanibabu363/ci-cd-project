pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scmGit(
                    branches: [[name: '*/main']],
                    extensions: [],
                    userRemoteConfigs: [[url: 'https://github.com/phanibabu363/ci-cd-project.git']]
                )
            }
        }

        stage('Check website files') {
            steps {
                sh 'test -f index.html && test -f style.css && test -f script.js'
            }
        }

        stage('Build Docker image') {
            steps {
                sh 'docker build -t ci-cd-project:latest .'
            }
        }
    }
}
