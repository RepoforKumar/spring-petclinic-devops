# Spring PetClinic — CI/CD with Jenkins, Docker and Amazon ECR

A hands-on DevOps project that automates the build, test, containerization and image publishing of the Spring PetClinic application. The pipeline uses a reusable Jenkins Shared Library and then updates a separate GitOps repository so Argo CD can deploy the new image to Amazon EKS.

> This repository uses the Spring PetClinic sample application as its application workload. The DevOps pipeline, Docker packaging and deployment automation are the focus of this project. Original application: [spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic).

## Architecture

The solution is split into three source repositories, with a clear separation between application CI, reusable pipeline logic, and Kubernetes desired state.

```mermaid
flowchart LR
    subgraph GITHUB["GitHub repositories"]
        APP["spring-petclinic-devops<br/>Application source + Jenkinsfile"]
        LIB["jenkins-shared-library<br/>Reusable Groovy steps"]
        GITOPS["spring-petclinic-gitops<br/>Kubernetes manifests"]
    end

    subgraph CI["Jenkins CI pipeline"]
        JOB["Pipeline job"]
        BUILD["Maven package + tests"]
        IMAGE["Docker build<br/>Tag = BUILD_NUMBER"]
        PUSH["Authenticate + push image"]
        UPDATE["Update deployment.yaml"]
        COMMIT["Commit + push GitOps change"]
        JOB --> BUILD --> IMAGE --> PUSH --> UPDATE --> COMMIT
    end

    ECR[("Amazon ECR<br/>spring-petclinic:<tag>")]
    ARGO["Argo CD<br/>watches GitOps main"]
    subgraph EKS["Amazon EKS cluster"]
        DEPLOY["Kubernetes Deployment<br/>2 replicas"]
        SVC["ClusterIP Service<br/>80 → 8080"]
        PODS["Spring PetClinic pods"]
        DEPLOY --> PODS
        SVC --> PODS
    end
    USERS["Browser / tester"]

    APP --> JOB
    LIB -. "loaded by Jenkins" .-> JOB
    PUSH --> ECR
    COMMIT --> GITOPS
    GITOPS --> ARGO
    ARGO --> DEPLOY
    USERS --> SVC

    TF["Terraform<br/>provisions EKS infrastructure"] -. "cluster provisioned separately" .-> EKS
```

### Responsibility boundaries

- **Application repository:** Java application source, Dockerfile and Jenkinsfile. Jenkins checks out this repository to start the CI workflow.
- **Shared Library repository:** reusable Groovy steps imported by the Jenkinsfile. It keeps build, test, Docker, ECR and GitOps operations out of the application pipeline's main definition.
- **GitOps repository:** the desired Kubernetes Deployment and Service configuration. Jenkins changes the image tag here; it does not directly deploy the application with `kubectl`.
- **Amazon ECR:** stores versioned container images. The Jenkins build number is used as the image tag.
- **Argo CD:** monitors the GitOps repository and reconciles the Kubernetes resources in EKS to match Git.
- **Terraform:** provisions the EKS infrastructure separately. Cluster provisioning is deliberately outside the application GitOps repository.

### Example deployment flow

For the verified Jenkins build `10`, the pipeline pushed the image `spring-petclinic:10`, committed the updated image reference to the GitOps repository, and Argo CD reported the application as **Synced** and **Healthy**. The EKS Deployment was configured to use the `:10` image and both application pods were Ready.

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

## Deployment Evidence

### Jenkins CI/CD Pipeline - Successful Build #10

![Jenkins successful pipeline build](docs/images/jenkins-build-10.png)

### Argo CD - Application Synced and Healthy

![Argo CD application health](docs/images/argocd-synced-healthy.png)

### Spring PetClinic - Running Application on EKS

![Spring PetClinic application](docs/images/spring-petclinic-home.png)

---

## Security and cost notes

- Keep credentials out of source control; use IAM roles and Jenkins credentials.
- Restrict the Jenkins IAM identity to the ECR actions and repository resources required by the lab.
- This is a learning/portfolio implementation, not a production-hardened deployment.
- EKS worker nodes, EC2 instances, load balancers, NAT gateways and other AWS resources can incur charges while running. Review and remove lab infrastructure when finished.

## What this project demonstrates

Jenkins Declarative Pipeline, Jenkins Shared Libraries, Maven build and tests, Docker image creation, Amazon ECR, secure Git credential handling, GitOps repository updates, Argo CD integration and Kubernetes deployment on Amazon EKS.

## Step-by-step: reproduce the complete CI-to-GitOps workflow

This sequence assumes Jenkins, the Shared Library, Amazon ECR, the GitOps repository, and an EKS cluster with Argo CD are already configured as described above.

1. Prepare the application source and verify the Maven build:
   ```bash
   git clone https://github.com/RepoforKumar/spring-petclinic-devops.git
   cd spring-petclinic-devops
   mvn clean package
   ```
2. In Jenkins, configure the Global Pipeline Library with name `devops-shared-library`, repository `jenkins-shared-library`, and default version `main`. Its name must match the Jenkinsfile library declaration.
3. Add the GitHub credential with ID `github-gitops-credentials`. Ensure the Jenkins agent has an IAM identity permitted to authenticate to and push to the target ECR repository. Keep credentials outside source control.
4. Create a Jenkins Pipeline job using **Pipeline script from SCM**. Set the repository URL to this project, branch to `*/main`, and script path to `Jenkinsfile`.
5. Run the job and provide `AWS_ACCOUNT_ID` and `AWS_REGION` when prompted. Follow the build, test, image, ECR, and GitOps stages in the Jenkins console.
6. Verify the new build-number image tag exists in ECR and that `kubernetes/deployment.yaml` in the GitOps repository references that tag.
7. Verify Argo CD reports the application as **Synced** and **Healthy**. Then check the Kubernetes rollout:
   ```bash
   kubectl get deployment,pods,svc
   kubectl describe deployment spring-petclinic
   ```
   Confirm the expected replicas are Ready and the Deployment uses the new image tag. Use the port-forward command documented above to test the UI.
8. For a later build, repeat the Jenkins run. Each build publishes a new tag and commits the desired image reference to Git; Argo CD reconciles that change. Git remains the source of truth.

### Cleanup

Remove the application through its GitOps source or Argo CD Application according to the GitOps repository instructions. Remove any separately created ingress/load balancer and EKS infrastructure using the owning configuration. Do not delete shared EKS infrastructure if other workloads depend on it.
