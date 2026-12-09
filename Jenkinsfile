
pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'puttisan'
    }

    stages {
        stage('Build and Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'HUB_USER',
                        passwordVariable: 'HUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set -e

                        IMAGE="docker.io/${DOCKERHUB_USER}/cs406-app:${BUILD_NUMBER}"

                        docker build -t "$IMAGE" app

                        set +x
                        printf '%s' "$HUB_TOKEN" | docker login \
                            --username "$HUB_USER" \
                            --password-stdin

                        docker push "$IMAGE"

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Docker VM') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'target-ssh',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    sh '''
                        set -e

                        IMAGE="docker.io/${DOCKERHUB_USER}/cs406-app:${BUILD_NUMBER}"

                        SSH_OPTS="-o BatchMode=yes -o StrictHostKeyChecking=yes -o IdentitiesOnly=yes -i $SSH_KEY"

                        ssh $SSH_OPTS "$SSH_USER@docker" "
                            docker pull $IMAGE &&
                            (docker rm -f cs406-app || true) &&
                            docker run -d \
                                --name cs406-app \
                                --restart unless-stopped \
                                -p 4444:4444 \
                                $IMAGE
                        "
                    '''
                }
            }
        }
    }
}
