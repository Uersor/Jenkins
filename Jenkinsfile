pipeline {
    agent any

    environment {
        LOG = '/var/log/apache2/access.log'
    }

    stages {
        stage('Install Apache') {
            steps {
                sh 'sudo apt-get update'
                sh 'sudo apt-get install -y apache2'
            }
        }

        stage('Start and verify') {
            steps {
                sh 'sudo systemctl enable --now apache2'
                sh 'systemctl is-active apache2'
                sh 'curl -fsS -o /dev/null http://localhost/'
            }
        }

        stage('Fake requests') {
            steps {
                sh 'curl -s -o /dev/null -w "%{http_code}\\n" http://localhost/no-such-page'
                sh 'curl -s -o /dev/null -w "%{http_code}\\n" http://localhost/.htaccess'
                sh 'curl -s -o /dev/null -w "%{http_code}\\n" -X FOO http://localhost/'
            }
        }

        stage('Check logs') {
            steps {
                sh '''
                    sudo cat "$LOG" > access.copy
                    awk '$9 ~ /^4[0-9][0-9]$/' access.copy > errors_4xx.log
                    awk '$9 ~ /^5[0-9][0-9]$/' access.copy > errors_5xx.log

                    echo "4xx errors: $(wc -l < errors_4xx.log)"
                    tail -n 10 errors_4xx.log
                    echo "5xx errors: $(wc -l < errors_5xx.log)"
                    tail -n 10 errors_5xx.log
                '''
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'errors_*.log'
        }
    }
}
