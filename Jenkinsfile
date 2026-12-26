
pipeline {
    agent any

    tools {
        jdk 'jdk17'
        nodejs 'node1'
    }

    stages {

        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Nikhil-Khadgi1860/Starbucks-Application.git'
            }
        }

        stage('Install NPM Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t starbucks:latest .'
            }
        }

        stage('Tag & Push to DockerHub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKER_TOKEN" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker tag starbucks:latest \
                            "$DOCKER_USER/starbucks:latest"

                        docker push "$DOCKER_USER/starbucks:latest"

                        docker logout
                    '''
                }
            }
        }
    }
}

