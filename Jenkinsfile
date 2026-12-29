pipeline {
    agent any

    tools {
        jdk 'java 21'
        maven 'maven'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/Vaishnavi-Bhoite/Space_project.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Transfer Files to Docker Server') {
            steps {
                sshPublisher(
                    publishers: [
                        sshPublisherDesc(
                            configName: 'docker-server',
                            transfers: [
                                sshTransfer(
                                    sourceFiles: 'webapp/target/*.war',
                                    removePrefix: 'webapp/target/',
                                    remoteDirectory: '.',
                                    flatten: true
                                ),
                                sshTransfer(
                                    sourceFiles: 'Dockerfile',
                                    remoteDirectory: '.',
                                    flatten: true
                                )
                            ],
                            verbose: true
                        )
                    ]
                )
            }
        }

        stage('Docker Build & Push') {
            steps {
                sshPublisher(
                    publishers: [
                        sshPublisherDesc(
                            configName: 'docker-server',
                            transfers: [
                                sshTransfer(
                                    execCommand: '''
                                        cd /opt/docker
                                        docker build -t vaishnavibhoite/spaceproject1:latest .
                                        docker push vaishnavibhoite/spaceproject1:latest
                                    '''
                                )
                            ],
                            verbose: true
                        )
                    ]
                )
            }
        }

        stage('Deploy Application') {
            steps {
                sshPublisher(
                    publishers: [
                        sshPublisherDesc(
                            configName: 'docker-server',
                            transfers: [
                                sshTransfer(
                                    execCommand: '''
                                        cd /opt/docker
                                        docker pull vaishnavibhoite/spaceproject1:latest
                                        docker stop spaceproject1 || true
                                        docker rm spaceproject1 || true
                                        docker run -d \
                                            --name spaceproject1 \
                                            -p 8080:8080 \
                                            --restart unless-stopped \
                                            vaishnavibhoite/spaceproject1:latest
                                    '''
                                )
                            ],
                            verbose: true
                        )
                    ]
                )
            }
        }
    }

    post {
        success {
            echo 'Build Successful!'
        }
        failure {
            echo 'Build Failed!'
        }
    }
}
