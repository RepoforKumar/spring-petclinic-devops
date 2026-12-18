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
            steps {
                dir('gitops') {
                    git branch: 'main',
                        credentialsId: 'github-gitops-credentials',
                        url: "${GITOPS_REPO}"
                }
            }
        }

        stage('Update GitOps Image Tag') {
            steps {
                dir('gitops') {
                    sh """
                        sed -i 's|spring-petclinic:[0-9]*|spring-petclinic:${BUILD_NUMBER}|' kubernetes/deployment.yaml

                        echo "Updated image:"
                        grep 'image:' kubernetes/deployment.yaml
                    """
                }
            }
        }

        stage('Push GitOps Changes') {
            steps {
                dir('gitops') {
                    withCredentials([gitUsernamePassword(
                        credentialsId: 'github-gitops-credentials',
                        gitToolName: 'Default'
                    )]) {
                        sh '''
                            git config user.name "Jenkins"
                            git config user.email "jenkins@localhost"

                            git add kubernetes/deployment.yaml

                            if git diff --cached --quiet; then
                                echo "No GitOps changes to commit."
                            else
                                git commit -m "Update Spring PetClinic image to build ${BUILD_NUMBER}"
                                git push https://github.com/RepoforKumar/spring-petclinic-gitops.git HEAD:main
                            fi
                        '''
                    }
                }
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
