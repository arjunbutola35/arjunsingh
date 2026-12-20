pipeline {
    agent any

    environment {
        TARGET_USER = 'ec2-user'
        SSH_CRED_ID = 'ec2-deploy-ssh'
        IP_CRED_ID  = 'apache-server-ip'
    }

    stages {
        stage('Deploy to Apache') {
            steps {
                withCredentials([string(credentialsId: IP_CRED_ID, variable: 'TARGET_HOST')]) {
                    sshagent(credentials: [SSH_CRED_ID]) {
                        sh '''
                            scp -o StrictHostKeyChecking=no index.html ${TARGET_USER}@${TARGET_HOST}:/tmp/index.html
                            ssh -o StrictHostKeyChecking=no ${TARGET_USER}@${TARGET_HOST} '
                                sudo dnf install -y httpd
                                sudo systemctl enable --now httpd
                                sudo cp /tmp/index.html /var/www/html/index.html
                                sudo systemctl reload httpd
                            '
                        '''
                    }
                }
            }
        }

        stage('Verify') {
            steps {
                withCredentials([string(credentialsId: IP_CRED_ID, variable: 'TARGET_HOST')]) {
                    sh "curl -fsS http://${TARGET_HOST}/ | grep -q 'Deployed via Jenkins'"
                }
            }
        }
    }
}
