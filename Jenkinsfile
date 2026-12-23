pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    environment {
        APP_NAME = 'shopcalc-71'
        APP_PORT = '8071'
        REG_NO   = 'FA23-BSE-071'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn -B compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t ${APP_NAME}:${BUILD_NUMBER} ."
            }
        }

        stage('Manual Approval') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input message: "Approve deployment of ${APP_NAME}:${BUILD_NUMBER} to port ${APP_PORT}?"
                }
            }
        }

        stage('Deploy') {
            steps {
                sh """
                    docker rm -f ${APP_NAME} || true
                    docker run -d --name ${APP_NAME} \
                        -e REG_NO=${REG_NO} \
                        -p ${APP_PORT}:8080 \
                        --restart unless-stopped \
                        ${APP_NAME}:${BUILD_NUMBER}
                """
            }
        }

        stage('Smoke Test') {
            steps {
                sh """
                    sleep 3
                    R1=\$(curl -s http://localhost:${APP_PORT}/score?x=5 | tr -d '\\r\\n')
                    R2=\$(curl -s http://localhost:${APP_PORT}/score?x=10 | tr -d '\\r\\n')
                    echo "score(5)=\$R1, score(10)=\$R2"
                    if [ "\$R1" != "56" ] || [ "\$R2" != "106" ]; then
                        echo "SMOKE TEST FAILED!"
                        exit 1
                    fi
                    echo "SMOKE TEST PASSED!"
                """
            }
        }
    }

    post {
        success {
            echo "SUCCESS: ${APP_NAME} build #${BUILD_NUMBER} deployed and verified on port ${APP_PORT}."
        }
        failure {
            echo "FAILURE: ${APP_NAME} build #${BUILD_NUMBER} failed. Check stage logs."
        }
        always {
            sh 'docker image prune -f'
        }
    }
}
