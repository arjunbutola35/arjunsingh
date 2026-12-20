pipeline {
    agent any

    environment {
        TARGET_HOST = '172.10.1.130'
        TARGET_USER = 'ec2-user'
        SSH_CRED_ID = 'ec2-deploy-ssh'
    }

    stages {
        stage('Create index.html') {
            steps {
                writeFile file: 'index.html', text: '''<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Apache CI/CD Demo</title>
</head>
<body>
  <h1>Deployed via Jenkins</h1>
  <p>Simple index.html rollout is working.</p>
</body>
</html>
'''
            }
        }

        stage('Deploy to Apache') {
            steps {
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

        stage('Verify') {
            steps {
                sh "curl -fsS http://${TARGET_HOST}/ | grep -q 'Deployed via Jenkins'"
            }
        }
    }
}
