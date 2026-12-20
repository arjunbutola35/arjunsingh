pipeline {
    agent any

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '15'))
    }

    environment {
        TARGET_USER  = 'ec2-user'
        SSH_CRED_ID  = 'ec2-deploy-ssh'
        IP_CRED_ID   = 'apache-server-ip'
        BACKUP_DIR   = '/var/backups/apache-site'
        RELEASE_TAG  = "${BUILD_NUMBER}-${GIT_COMMIT ? GIT_COMMIT.take(7) : 'local'}"
    }

    stages {
        stage('Validate & Build') {
            steps {
                sh '''
                    set -e
                    test -f index.html
                    # If you add a Node/static build later, run: npm ci && npm run build
                    grep -qi "<html" index.html
                    echo "Prepared release: ${RELEASE_TAG}"
                '''
            }
        }

        stage('Security & Secret Scan') {
            steps {
                sh '''
                    set -e
                    # Basic secret-pattern guard (upgrade to gitleaks / trivy in CI)
                    if grep -rnE "(AKIA[0-9A-Z]{16}|-----BEGIN (RSA|EC|OPENSSH) PRIVATE KEY-----)" . --exclude-dir=.git; then
                        echo "Potential secret detected in repository"
                        exit 1
                    fi
                '''
            }
        }

        stage('Package Artifact') {
            steps {
                sh '''
                    set -e
                    mkdir -p dist
                    cp -r index.html dist/
                    tar -czf "site-${RELEASE_TAG}.tar.gz" -C dist .
                '''
            }
        }

        stage('Backup & Deploy to Apache') {
            steps {
                withCredentials([string(credentialsId: IP_CRED_ID, variable: 'TARGET_HOST')]) {
                    sshagent(credentials: [SSH_CRED_ID]) {
                        sh """
                            set -e
                            scp -o StrictHostKeyChecking=no "site-${RELEASE_TAG}.tar.gz" "${TARGET_USER}@${TARGET_HOST}:/tmp/"
                            ssh -o StrictHostKeyChecking=no "${TARGET_USER}@${TARGET_HOST}" '
                                set -e
                                sudo mkdir -p ${BACKUP_DIR} /tmp/site-stage
                                if [ -f /var/www/html/index.html ]; then
                                    sudo tar -czf ${BACKUP_DIR}/backup-${BUILD_NUMBER}.tar.gz -C /var/www/html .
                                fi
                                sudo rm -rf /tmp/site-stage/*
                                sudo tar -xzf /tmp/site-${RELEASE_TAG}.tar.gz -C /tmp/site-stage
                                sudo cp -r /tmp/site-stage/* /var/www/html/
                                sudo httpd -t
                                sudo systemctl reload httpd
                                rm -f /tmp/site-${RELEASE_TAG}.tar.gz
                            '
                        """
                    }
                }
            }
        }

        stage('Smoke Test') {
            steps {
                withCredentials([string(credentialsId: IP_CRED_ID, variable: 'TARGET_HOST')]) {
                    sh """
                        set -e
                        curl -fsS "http://${TARGET_HOST}/" | grep -q "Deployed via Jenkins"
                    """
                }
            }
        }
    }

    post {
        failure {
            withCredentials([string(credentialsId: IP_CRED_ID, variable: 'TARGET_HOST')]) {
                sshagent(credentials: [SSH_CRED_ID]) {
                    sh """
                        ssh -o StrictHostKeyChecking=no "${TARGET_USER}@${TARGET_HOST}" '
                            if [ -f ${BACKUP_DIR}/backup-${BUILD_NUMBER}.tar.gz ]; then
                                sudo rm -rf /var/www/html/*
                                sudo tar -xzf ${BACKUP_DIR}/backup-${BUILD_NUMBER}.tar.gz -C /var/www/html/
                                sudo systemctl reload httpd
                            fi
                        ' || true
                    """
                }
            }
        }
        cleanup {
            sh 'rm -rf dist site-*.tar.gz'
        }
    }
}
