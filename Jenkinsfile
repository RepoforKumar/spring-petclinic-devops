
@Library('devops-shared-library') _

pipeline {
    agent any

    environment {
        AWS_ACCOUNT_ID = '271111372906'
        AWS_REGION = 'us-west-2'
        IMAGE_NAME = 'spring-petclinic'
    }

    stages {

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
                ecrLogin(AWS_ACCOUNT_ID, AWS_REGION)
            }
        }

        stage('Push Image to ECR') {
            steps {
                pushToEcr(
                    IMAGE_NAME,
                    "${BUILD_NUMBER}",
                    AWS_ACCOUNT_ID,
                    AWS_REGION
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

