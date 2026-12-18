# Spring PetClinic — CI/CD with Jenkins, Docker and Amazon ECR

A hands-on DevOps project that automates the build, test, containerization and image publishing of the Spring PetClinic application. The pipeline uses a reusable Jenkins Shared Library and then updates a separate GitOps repository so Argo CD can deploy the new image to Amazon EKS.

> This repository uses the Spring PetClinic sample application as its application workload. The DevOps pipeline, Docker packaging and deployment automation are the focus of this project. Original application: [spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic).

## Architecture

```mermaid
flowchart TD
    A[Application source on GitHub] --> B[Jenkins Pipeline]
    B --> C[Jenkins Shared Library]
    C --> D[Maven build]
    D --> E[Maven tests]
    E --> F[Build Docker image]
    F --> G[Authenticate to Amazon ECR]
    G --> H[Push versioned image to ECR]
    H --> I[Checkout GitOps repository]
    I --> J[Update Kubernetes deployment image tag]
    J --> K[Commit and push GitOps change]
    K --> L[Argo CD detects Git change]
    L --> M[Amazon EKS deployment]
```

The pipeline uses the Jenkins build number as the Docker image tag. For example, Jenkins build `10` publishes `spring-petclinic:10` and updates the GitOps deployment manifest to reference that tag.

## Repositories in this project

| Repository | Responsibility |
|---|---|
| [Application and CI pipeline](https://github.com/RepoforKumar/spring-petclinic-devops) | Spring PetClinic source, Dockerfile and Jenkinsfile |
| [Jenkins Shared Library](https://github.com/RepoforKumar/jenkins-shared-library) | Reusable Groovy pipeline steps |
| [GitOps manifests](https://github.com/RepoforKumar/spring-petclinic-gitops) | Kubernetes Deployment and Service, plus Argo CD Application |

## CI/CD workflow

1. Jenkins checks out the application repository.
2. The `buildApp()` shared-library step runs `mvn clean package -DskipTests`.
3. The `testApp()` step runs `mvn test`.
4. The `buildImage()` step builds a Docker image tagged with the Jenkins build number.
5. Jenkins authenticates to Amazon ECR using the AWS CLI and pushes the image.
6. Jenkins checks out the GitOps repository using a Jenkins GitHub credential.
7. The pipeline updates the image tag in `kubernetes/deployment.yaml`.
8. Jenkins commits and pushes the manifest change.
9. Argo CD detects the Git change and synchronizes the application to EKS.

The Maven package and test operations are separate pipeline stages. The package command skips tests because the test stage runs them explicitly afterward.

## Repository contents

```text
.
├── Dockerfile
├── Jenkinsfile
├── pom.xml
└── src/
    ├── main/
    └── test/
```

The Jenkinsfile imports the globally configured library using:

```groovy
@Library('devops-shared-library') _
```

The pipeline is intentionally kept concise; implementation details for build, test, Docker, ECR and GitOps operations live in the Shared Library repository.

## Prerequisites

- Jenkins with Pipeline and Git plugins.
- Java 17-compatible build environment and Maven.
- Docker Engine available to the Jenkins agent.
- AWS CLI configured on the Jenkins agent.
- An AWS identity for Jenkins with permissions to authenticate to and push images to the target ECR repository.
- An existing ECR repository named `spring-petclinic`.
- The `devops-shared-library` configured in Jenkins under **Manage Jenkins → System → Global Pipeline Libraries**, using this repository and the `main` branch.
- A Jenkins username/password credential for GitHub write access to the GitOps repository. The credential ID used by this pipeline is `github-gitops-credentials`.

Do not put AWS keys, GitHub tokens or passwords in the Jenkinsfile or repository. Use IAM roles or securely stored Jenkins credentials.

## Configure and run the Jenkins job

1. Configure the Global Pipeline Library:
   - Name: `devops-shared-library`
   - Default version: `main`
   - SCM: Git
   - Repository URL: `https://github.com/RepoforKumar/jenkins-shared-library.git`
2. Add the GitHub credential with ID `github-gitops-credentials`. It must have permission to read and push to the GitOps repository.
3. Create a Jenkins Pipeline job configured as **Pipeline script from SCM**:
   - SCM: Git
   - Repository: `https://github.com/RepoforKumar/spring-petclinic-devops.git`
   - Branch: `*/main`
   - Script path: `Jenkinsfile`
4. Run the job and provide:
   - `AWS_ACCOUNT_ID`: your 12-digit AWS account ID.
   - `AWS_REGION`: the region containing your ECR repository, for example `us-west-2`.

The Jenkins agent needs the appropriate IAM permissions for ECR. The ECR repository must exist before the pipeline attempts to push the image.

## Run the application locally

With Java 17 and Maven installed:

```bash
mvn clean package
java -jar target/spring-petclinic-4.0.0-SNAPSHOT.jar
```

Then open [http://localhost:8080](http://localhost:8080).

To build the container after packaging:

```bash
docker build -t spring-petclinic:local .
docker run --rm -p 8080:8080 spring-petclinic:local
```

## Deployment and verification

The EKS cluster and its worker-node infrastructure are provisioned separately using Terraform. Argo CD is installed on the cluster separately; this repository's pipeline updates the GitOps repository and does not create the EKS infrastructure.

After a successful Jenkins run, verify:

- The Jenkins pipeline completed successfully.
- The new image tag exists in Amazon ECR.
- The GitOps repository contains the updated image tag.
- The Argo CD application reports **Synced** and **Healthy**.
- The Kubernetes Deployment has the expected image and its pods are Ready.

For a temporary local access path, after configuring `kubectl` for the cluster:

```bash
kubectl port-forward svc/spring-petclinic 8081:80
```

Open [http://localhost:8081](http://localhost:8081). Keep the port-forward process running while using the page.

## Security and cost notes

- Keep credentials out of source control; use IAM roles and Jenkins credentials.
- Restrict the Jenkins IAM identity to the ECR actions and repository resources required by the lab.
- This is a learning/portfolio implementation, not a production-hardened deployment.
- EKS worker nodes, EC2 instances, load balancers, NAT gateways and other AWS resources can incur charges while running. Review and remove lab infrastructure when finished.

## What this project demonstrates

Jenkins Declarative Pipeline, Jenkins Shared Libraries, Maven build and tests, Docker image creation, Amazon ECR, secure Git credential handling, GitOps repository updates, Argo CD integration and Kubernetes deployment on Amazon EKS.
