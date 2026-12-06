pipeline {
    agent any

    tools {
       go "1.27.3"
    }

    stages {
        stage('Build') {
            steps {
                dir('app') {
                  sh "go build main.go"
                }
            }
        }
        stage('Deploy') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'target-ssh',
                                 keyFileVariable: 'SSH_KEY', usernameVariable: 'SSH_USER')]) {
                    sh '''
                      OPTS="-o BatchMode=yes -o StrictHostKeyChecking=yes -o IdentitiesOnly=yes -i $SSH_KEY"
                      scp $OPTS app/main deploy/main.service $SSH_USER@target:/tmp/
                      ssh $OPTS $SSH_USER@target '
                        sudo install -m 755 /tmp/main /usr/local/bin/main
                        sudo install -m 644 /tmp/main.service /etc/systemd/system/main.service
                        sudo systemctl daemon-reload
                        sudo systemctl enable main
                        sudo systemctl restart main
                      '
                    '''
                }
            }
        }
    }
}
