pipeline {
    agent any

    environment {
        IMAGE = "ttl.sh/puttisan-cs406-app-${BUILD_NUMBER}:2h"
    }

    stages {
        stage('Build and Push Image') {
            steps {
                sh '''
                    set -e
                    docker build -t "$IMAGE" app
                    docker push "$IMAGE"
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withKubeConfig([
                    credentialsId: 'k8s-jenkins-robot-token',
                    serverUrl: 'https://kubernetes:6443'
                ]) {
                    sh '''
                        set -e
                        sed "s|IMAGE_PLACEHOLDER|$IMAGE|" k8s/pod.yaml > pod.rendered.yaml

                        # A Pod's container image can't be changed in place, so replace the Pod
                        kubectl delete pod myapp --ignore-not-found --wait=true
                        kubectl apply -f pod.rendered.yaml

                        kubectl wait --for=condition=Ready pod/myapp --timeout=120s
                        kubectl get pod myapp -o wide
                    '''
                }
            }
        }
    }
}
