
pipeline {

    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
        skipStagesAfterUnstable()

        timeout(time: 40, unit: 'MINUTES')

        buildDiscarder(
            logRotator(
                numToKeepStr: '20',
                artifactNumToKeepStr: '10'
            )
        )
    }

    parameters {
        booleanParam(
            name: 'DEPLOY_DEMO',
            defaultValue: true,
            description: 'Run the container and perform a smoke test'
        )
    }

    environment {
        APP_NAME = 'calculator-service'
        SONAR_PROJECT_KEY = 'calculator-service'
        SONAR_SERVER = 'SonarQube'
        SLACK_CHANNEL = '#jenkins-builds'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Code Checkout') {
            steps {
                deleteDir()
                checkout scm

                sh 'mkdir -p logs'

                echo 'Source code checkout completed'
            }
        }

        stage('Maven Compilation') {
            steps {
                sh '''#!/bin/bash
                    set -euo pipefail

                    mvn -B clean compile 2>&1 \
                        | tee logs/compile.log
                '''
            }
        }

        stage('Unit Test and Package') {
            steps {
                sh '''#!/bin/bash
                    set -euo pipefail

                    mvn -B verify 2>&1 \
                        | tee logs/test-package.log
                '''
            }

            post {
                always {
                    junit(
                        testResults: '**/target/surefire-reports/TEST-*.xml',
                        allowEmptyResults: false
                    )
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv("${env.SONAR_SERVER}") {

                    sh '''#!/bin/bash
                        set -euo pipefail

                        mvn -B sonar:sonar \
                            -Dsonar.projectKey="$SONAR_PROJECT_KEY" \
                            2>&1 | tee logs/sonar.log
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {

                    script {
                        def qualityGate = waitForQualityGate(
                            webhookSecretId: 'sonar-webhook-secret'
                        )

                        writeFile(
                            file: 'logs/quality-gate.log',
                            text: "Quality Gate: ${qualityGate.status}\n"
                        )

                        if (qualityGate.status != 'OK') {
                            error(
                                "Quality Gate failed: ${qualityGate.status}"
                            )
                        }

                        echo 'Quality Gate passed'
                    }
                }
            }
        }

        stage('Docker Image Build') {
            steps {
                sh '''#!/bin/bash
                    set -euo pipefail

                    docker build \
                        -t "$APP_NAME:$IMAGE_TAG" . \
                        2>&1 | tee logs/docker-build.log

                    docker image inspect \
                        "$APP_NAME:$IMAGE_TAG" \
                        > logs/image-inspect.json
                '''
            }
        }

        stage('Deploy and Smoke Test') {

            when {
                expression {
                    return params.DEPLOY_DEMO
                }
            }

            steps {
                sh '''#!/bin/bash
                    set -euo pipefail

                    docker run --rm \
                        "$APP_NAME:$IMAGE_TAG" \
                        2>&1 | tee logs/deployment.log

                    grep -Fq "Addition: 15" \
                        logs/deployment.log

                    grep -Fq "Division: 2" \
                        logs/deployment.log

                    echo "Smoke test passed" \
                        | tee -a logs/deployment.log
                '''
            }
        }
    }

    post {

        always {
            echo 'Archiving available build evidence'

            archiveArtifacts(
                artifacts: 'logs/**/*,target/app.jar,target/site/jacoco/**/*,target/surefire-reports/**/*',
                allowEmptyArchive: true,
                fingerprint: true,
                onlyIfSuccessful: false
            )
        }

        success {
            slackSend(
                channel: "${env.SLACK_CHANNEL}",
                color: 'good',
                tokenCredentialId: 'slack-token',
                failOnError: false,
                message: """
                    SUCCESS: ${env.JOB_NAME}
                    Build: #${env.BUILD_NUMBER}
                    Image: ${env.APP_NAME}:${env.IMAGE_TAG}
                    Details: ${env.BUILD_URL}
                """.stripIndent()
            )
        }

        failure {
            slackSend(
                channel: "${env.SLACK_CHANNEL}",
                color: 'danger',
                tokenCredentialId: 'slack-token',
                failOnError: false,
                message: """
                    FAILURE: ${env.JOB_NAME}
                    Build: #${env.BUILD_NUMBER}
                    Check pipeline logs.
                    Details: ${env.BUILD_URL}
                """.stripIndent()
            )
        }

        unstable {
            slackSend(
                channel: "${env.SLACK_CHANNEL}",
                color: 'warning',
                tokenCredentialId: 'slack-token',
                failOnError: false,
                message: "UNSTABLE: ${env.JOB_NAME} #${env.BUILD_NUMBER} - ${env.BUILD_URL}"
            )
        }

        aborted {
            slackSend(
                channel: "${env.SLACK_CHANNEL}",
                color: 'warning',
                tokenCredentialId: 'slack-token',
                failOnError: false,
                message: "ABORTED: ${env.JOB_NAME} #${env.BUILD_NUMBER} - ${env.BUILD_URL}"
            )
        }

        cleanup {
            echo 'Pipeline execution completed'
        }
    }
}
