
@Library('devops-shared-library') _

pipeline {
    agent any

    parameters {
        string(
            name: 'AWS_ACCOUNT_ID',
            defaultValue: '',
            description: 'Enter your AWS Account ID'
        )

        string(
            name: 'AWS_REGION',
            defaultValue: 'us-west-2',
            description: 'Enter your AWS Region'
        )
    }

    environment {
        IMAGE_NAME = 'spring-petclinic'
    }

    stages {

        stage('Validate Parameters') {
            steps {
                script {
                    if (!(params.AWS_ACCOUNT_ID ==~ /^[0-9]{12}$/)) {
                        error('Invalid AWS Account ID. Enter a 12-digit account ID.')
                    }

                    if (!(params.AWS_REGION ==~ /^[a-z]{2}(-gov)?-[a-z]+-[0-9]+$/)) {
                        error('Invalid AWS Region format.')
                    }
                }

                echo "AWS Account ID: ${params.AWS_ACCOUNT_ID}"
                echo "AWS Region: ${params.AWS_REGION}"
            }
        }

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/RepoforKumar/spring-petclinic-devops.git'
            }
        }

        stage('Build Application') {
            steps {
                buildApp()
            }
        }

        stage('Test Application') {
            steps {
                testApp()
            }
        }

        stage('Build Docker Image') {
            steps {
                buildImage(IMAGE_NAME, "${BUILD_NUMBER}")
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh 'docker images spring-petclinic'
            }
        }

        stage('ECR Login') {
            steps {
                ecrLogin(params.AWS_ACCOUNT_ID, params.AWS_REGION)
            }
        }

        stage('Push Image to ECR') {
            steps {
                pushToEcr(
                    IMAGE_NAME,
                    "${BUILD_NUMBER}",
                    params.AWS_ACCOUNT_ID,
                    params.AWS_REGION
                )
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'target/*.jar',
                             fingerprint: true
        }
    }
}

