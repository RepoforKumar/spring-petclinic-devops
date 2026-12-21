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

        booleanParam(
            name: 'UPDATE_GITOPS',
            defaultValue: false,
            description: 'Update GitOps repository after pushing image'
        )
    }

    environment {
        IMAGE_NAME = 'spring-petclinic'
        GITOPS_REPO = 'https://github.com/RepoforKumar/spring-petclinic-gitops.git'
    }

    stages {

        stage('Validate Parameters') {
            steps {
                script {
                    if (!(params.AWS_ACCOUNT_ID ==~ /^[0-9]{12}$/)) {
                        error('Invalid AWS Account ID.')
                    }

                    if (!(params.AWS_REGION ==~ /^[a-z]{2}(-gov)?-[a-z]+-[0-9]+$/)) {
                        error('Invalid AWS Region format.')
                    }
                }

                echo "AWS Account ID: ${params.AWS_ACCOUNT_ID}"
                echo "AWS Region: ${params.AWS_REGION}"
                echo "Update GitOps: ${params.UPDATE_GITOPS}"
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

        stage('Checkout GitOps Repository') {
            when {
                expression { params.UPDATE_GITOPS }
            }
            steps {
                checkoutGitOps(
                    GITOPS_REPO,
                    'github-gitops-credentials'
                )
            }
        }

        stage('Update GitOps Image Tag') {
            when {
                expression { params.UPDATE_GITOPS }
            }
            steps {
                updateGitOpsImage(
                    IMAGE_NAME,
                    "${BUILD_NUMBER}"
                )
            }
        }

        stage('Push GitOps Changes') {
            when {
                expression { params.UPDATE_GITOPS }
            }
            steps {
                pushGitOpsChanges(
                    'github-gitops-credentials',
                    GITOPS_REPO,
                    "Update Spring PetClinic image to build ${BUILD_NUMBER}"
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
