pipeline {
    agent any
    triggers {
        githubPush()
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'rm -rf tests && git clone --depth 1 https://github.com/abidurahmanshinwari2-art/assignment-3-tests.git tests'
            }
        }
        stage('Test') {
            steps {
                sh 'docker compose -f docker-compose.test.yml down -v || true'
                sh 'docker compose -f docker-compose.test.yml up --build --abort-on-container-exit --exit-code-from tests'
            }
            post {
                always {
                    sh 'docker compose -f docker-compose.test.yml down -v || true'
                }
            }
        }
        stage('Build') {
            steps {
                sh 'docker compose -f docker-compose.yml up -d --build'
            }
        }
    }
    post {
        always {
            script {
                def authorEmail = sh(script: 'git log -1 --format=%ae', returnStdout: true).trim()
                emailext(
                    subject: "Assignment 3 tests ${currentBuild.currentResult}: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                    body: """Test result: ${currentBuild.currentResult}
Job: ${env.JOB_NAME}
Build: ${env.BUILD_URL}
Pushed by: ${authorEmail}

The address above is the author email of the commit that triggered this build.
""",
                    to: authorEmail,
                    from: 'abidurahmanshinwari2@gmail.com',
                    attachLog: true
                )
            }
        }
    }
}
