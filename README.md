
# Mini DevOps — End-to-End CI/CD Pipeline

## Project Overview

Mini DevOps is a hands-on DevOps and DevSecOps project
demonstrating an automated software delivery lifecycle,
from source code management to Kubernetes deployment.

The project uses a containerized Python Flask API to
demonstrate automated testing, Docker image building,
vulnerability scanning, versioned image publishing,
Kubernetes deployment, health checks, automatic rollback,
and local resource cleanup.

The infrastructure runs in a local Linux environment
using Jenkins, Docker, and Minikube.

## Key Features

- Automated CI/CD pipeline using Jenkins
- Source code management with Git and GitHub
- Automated Python testing using Pytest
- Docker image building and versioning
- Vulnerability scanning using Trivy
- Security gate blocking critical vulnerabilities
- Automated publishing to Docker Hub
- Kubernetes rolling deployments
- Readiness and liveness probes
- Automatic rollback on rollout or health check failure
- Kubernetes Role-Based Access Control (RBAC)
- Non-root container execution
- CPU and memory resource management
- Automatic local Docker image cleanup
- Automatic pipeline triggering through SCM polling

## Architecture

```mermaid
flowchart TD
    A[Developer / VS Code] -->|Git Push| B[GitHub]
    B -->|SCM Polling| C[Jenkins]
    C --> D[Python Tests]
    D --> E[Docker Build]
    E --> F[Trivy Security Scan]
    F --> G{Security Gate}
    G -->|Pass| H[Docker Push]
    G -->|Fail| X[Pipeline Failure]
    H --> I[Docker Hub]
    H --> J[Kubernetes Auth Test]
    J --> K[Kubernetes Deployment]
    I -->|Container Image| K
    K --> L{Rollout and Health Check}
    L -->|Pass| M[Deployment Success]
    L -->|Fail| N[Automatic Rollback]
    N --> X
    M --> O[Docker Cleanup]
    X --> O
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Linux | Development environment |
| Python 3.12 | Application development |
| Flask | REST API |
| Pytest | Automated testing |
| Git | Version control |
| GitHub | Source code repository |
| Docker | Containerization |
| Docker Hub | Container registry |
| Jenkins | CI/CD automation |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| Trivy | Vulnerability scanning |
| Bash | Automation and scripting |
| YAML | Kubernetes configuration |
| Groovy | Jenkins pipeline definition |

## Repository Structure

```text
mini-devops/
├── .dockerignore
├── .gitignore
├── Dockerfile
├── Jenkinsfile
├── app.py
├── deployment.yaml
├── jenkins-rbac.yaml
├── requirements-dev.txt
├── requirements.txt
├── service.yaml
├── test_app.py
└── README.md
```

| File | Description |
|---|---|
| app.py | Flask application |
| test_app.py | Automated health endpoint test |
| Dockerfile | Container image build instructions |
| Jenkinsfile | Declarative CI/CD pipeline |
| deployment.yaml | Kubernetes deployment configuration |
| service.yaml | Kubernetes NodePort service |
| jenkins-rbac.yaml | Jenkins Kubernetes access control |
| requirements.txt | Application dependencies |
| requirements-dev.txt | Development and testing dependencies |
| .dockerignore | Docker build context exclusions |
| .gitignore | Git tracking exclusions |
| README.md | Project documentation |

## Application Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | / | Application welcome message |
| GET | /health | Application health status |

Example health response:

```json
{
    "status": "healthy"
}
```

The application listens on port 5000 inside the container.

## CI/CD Pipeline

The Jenkins pipeline automatically executes when changes
are detected in the GitHub repository.

Concurrent builds are disabled to prevent overlapping
deployments and conflicts involving temporary image tags.

SCM polling is configured using:

```groovy
pollSCM('H/2 * * * *')
```

### Pipeline Stages

| Stage | Description |
|---|---|
| Hello | Initial pipeline confirmation |
| Python Tests | Create a virtual environment, install dependencies, and execute Pytest |
| Docker Build | Build the application container image |
| Security Scan | Scan the image and enforce the vulnerability policy |
| Docker Push | Tag and publish the image to Docker Hub |
| Kubernetes Auth Test | Verify Kubernetes authentication and deployment access |
| Kubernetes Deployment | Update the application image and verify deployment health |
| Post Actions | Remove temporary local Docker image tags |

### Image Versioning

The application image is initially built using a temporary
CI tag:

```text
amnontt/mini-devops:ci
```

After passing the security gate, the image is tagged using
the Jenkins build number:

```text
amnontt/mini-devops:<BUILD_NUMBER>
```

Versioned tags allow individual builds to be identified
and previous application versions to be restored.

## Kubernetes Configuration

The application is deployed to a local Minikube cluster.

| Configuration | Value |
|---|---|
| Deployment | mini-devops |
| Container | flask-api |
| Replicas | 2 |
| Namespace | default |
| Container Port | 5000 |
| Service Port | 80 |
| NodePort | 30080 |
| Service Type | NodePort |
| Image Pull Policy | IfNotPresent |

### Resource Management

| Resource | Request | Limit |
|---|---|---|
| CPU | 100m | 250m |
| Memory | 64Mi | 128Mi |

Resource requests assist Kubernetes with scheduling,
while resource limits restrict container resource usage.

### Health Probes

Both readiness and liveness probes use the `/health`
endpoint.

| Setting | Value |
|---|---|
| Path | /health |
| Port | 5000 |
| Initial Delay | 10 seconds |
| Period | 10 seconds |

The readiness probe determines whether a container
is ready to receive traffic.

The liveness probe allows Kubernetes to restart an
unhealthy container.

## Security and DevSecOps

### Non-Root Container

The Docker image creates a dedicated application user
with UID 10001.

The application runs without root privileges.

```dockerfile
RUN useradd --create-home --uid 10001 appuser

USER 10001
```

### Kubernetes Security Context

The container security context includes:

- Non-root execution
- User ID 10001
- Group ID 10001
- Privilege escalation disabled
- All Linux capabilities dropped
- RuntimeDefault seccomp profile

These settings reduce the privileges available to
the application container.

### Vulnerability Scanning

Trivy scans the application image before it is
published to Docker Hub.

The pipeline performs two scans:

1. Report HIGH and CRITICAL vulnerabilities.
2. Fail the pipeline if CRITICAL vulnerabilities
   are detected.

| Severity | Policy |
|---|---|
| LOW | Not included in the configured report |
| MEDIUM | Not included in the configured report |
| HIGH | Report |
| CRITICAL | Report and block deployment |

During build #37, Trivy reported 53 HIGH findings
and zero CRITICAL findings.

The current policy permits HIGH findings and is
intended for a learning environment rather than
a production security standard.

A dedicated Docker volume preserves the Trivy
vulnerability database between builds.

### Credentials Management

Sensitive credentials are managed using Jenkins
Credentials rather than being stored in the source code.

| Credential ID | Type |
|---|---|
| dockerhub-credentials | Username with password/token |
| kubernetes-token | Secret text |

Docker Hub authentication uses password-stdin.

A temporary Docker configuration directory is created
during authentication and removed when the shell exits.

Kubernetes authentication uses a ServiceAccount token.

### Kubernetes RBAC

Jenkins uses a dedicated ServiceAccount named:

```text
jenkins-deployer
```

The Kubernetes Role grants access to the mini-devops
Deployment in the default namespace.

Configured permissions:

- get
- patch
- list
- watch

The Role restricts access to the named deployment.
It does not grant unrestricted cluster administrator
permissions.

## Automatic Rollback

Before deploying a new application version, Jenkins
retrieves the currently configured container image.

The pipeline then:

1. Updates the deployment to the new image.
2. Waits for the rolling deployment to complete.
3. Executes an HTTP health check.
4. Restores the previous image if rollout verification
   or the HTTP health check fails.
5. Verifies the restored deployment.
6. Marks the pipeline as failed.

The rollout timeout is 120 seconds.

The HTTP health check timeout is 10 seconds.

The rollback mechanism restores the previous container
image rather than reverting the entire Kubernetes
deployment configuration.

## Automatic Resource Cleanup

The Jenkins post-always block removes the temporary
local CI image tag and the current build's image tag.

Cleanup is configured to run after both successful
and failed pipeline executions.

Docker image removal exit codes are captured so that
ordinary cleanup command failures do not overwrite
the main pipeline result.

Images published to Docker Hub are not deleted.

The cleanup mechanism does not perform global Docker
pruning or remove the Trivy cache volume.

## Getting Started

### Prerequisites

- Linux environment
- Git
- Python 3.12
- Docker
- Minikube
- kubectl
- Jenkins with Pipeline and Docker Pipeline plugins
- Docker Hub account

### Clone the Repository

```bash
git clone https://github.com/itayfaragi2-cyber/mini-devops.git
cd mini-devops
```

### Run the Application Locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
python app.py
```

From another terminal:

```bash
curl http://localhost:5000/health
```

### Run Automated Tests

```bash
pytest -v
```

Expected result:

```text
test_app.py::test_health PASSED
```

### Build and Run with Docker

```bash
docker build -t mini-devops:local .
docker run --rm -p 5000:5000 mini-devops:local
```

Verify the application from another terminal:

```bash
curl --fail http://localhost:5000/health
```

Stop any locally running Flask instance before
starting the Docker container on the same host port.

### Deploy to Kubernetes

```bash
minikube start

kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

kubectl rollout status deployment/mini-devops
kubectl get pods
kubectl get services
```

The deployment manifest uses a published bootstrap
image from Docker Hub.

Subsequent Jenkins builds update the running deployment
to their corresponding versioned image.

Retrieve the Minikube IP:

```bash
minikube ip
```

Verify application health:

```bash
curl --fail "http://$(minikube ip):30080/health"
```

### Configure Kubernetes Access for Jenkins

Create the dedicated ServiceAccount:

```bash
kubectl create serviceaccount jenkins-deployer -n default
```

Apply the RBAC configuration:

```bash
kubectl apply -f jenkins-rbac.yaml
```

Verify deployment permissions:

```bash
kubectl auth can-i patch deployment/mini-devops \
    --as=system:serviceaccount:default:jenkins-deployer \
    -n default
```

Verify that deletion is not permitted:

```bash
kubectl auth can-i delete deployment/mini-devops \
    --as=system:serviceaccount:default:jenkins-deployer \
    -n default
```

Generate a short-lived ServiceAccount token:

```bash
kubectl create token jenkins-deployer \
    -n default \
    --duration=24h
```

Store the generated token securely in Jenkins
Credentials using the ID kubernetes-token.

Never commit the token to the Git repository.

### Configure Jenkins

Create a Jenkins Pipeline job using Pipeline script
from SCM.

| Setting | Value |
|---|---|
| SCM | Git |
| Repository | Project GitHub repository |
| Branch | */main |
| Script Path | Jenkinsfile |

The Jenkins execution environment must have:

- Access to a Docker daemon
- kubectl installed
- curl installed
- Network access to the Kubernetes API
- Network access to the application health endpoint
- A kubeconfig containing the cluster endpoint and CA
- The required Jenkins credentials

Update IMAGE_NAME and HEALTH_URL in the Jenkinsfile
to match your own registry and Minikube environment.

For a different Docker Hub repository, also update
the bootstrap image in deployment.yaml.

The current project uses a Docker-based Jenkins
environment with a separate Docker daemon and
network access to Minikube.

The Jenkins infrastructure and network configuration
must be prepared before running the pipeline.

## Verification and Troubleshooting

### Check Deployment Status

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

### Inspect Application Logs

```bash
kubectl logs deployment/mini-devops
```

### Inspect Deployment Events

```bash
kubectl describe deployment mini-devops
kubectl get events --sort-by=.lastTimestamp
```

### Verify Non-Root Execution

```bash
kubectl exec deployment/mini-devops -- id
```

Expected user ID:

```text
uid=10001(appuser)
```

### Verify the Deployed Image

```bash
kubectl get deployment mini-devops \
    -o jsonpath='{.spec.template.spec.containers[0].image}'
```

### Verify Application Health

```bash
curl --fail "http://$(minikube ip):30080/health"
```

### Inspect Jenkins Docker Storage

For the original Jenkins container configuration:

```bash
docker exec my-jenkins docker system df
```

## Known Limitations

This project is designed as a local DevOps learning
environment and is not intended to represent a
production-ready infrastructure.

Current limitations include:

- Flask uses its built-in development server.
- The Kubernetes cluster runs locally using Minikube.
- Kubernetes authentication requires manual token renewal.
- Jenkins infrastructure setup is not fully automated.
- Some container images use mutable tags.
- HIGH vulnerabilities are reported but do not block
  deployment.
- Trivy accesses the Docker daemon socket, which
  provides privileged access to the daemon.
- The application health endpoint does not validate
  external dependencies.
- The smoke test checks HTTP success rather than
  validating the JSON response body.
- Automated application testing currently covers
  one health endpoint test.
- Cleanup after a successful build has been verified;
  cleanup after a failed build requires further validation.
- The bootstrap deployment manifest may differ from
  the currently deployed image version.
- Rollback restores the previous image, not the full
  deployment configuration.

## Future Improvements

- Prometheus and Grafana monitoring
- Centralized application logging
- Infrastructure as Code using Terraform
- Helm-based Kubernetes deployment
- GitOps using Argo CD
- Production WSGI server
- Expanded automated testing
- Improved vulnerability remediation policy
- Automated Jenkins infrastructure provisioning
- Short-lived automated authentication
- Immutable container image references
- Deployment to a managed cloud Kubernetes service

## Project Status

The core CI/CD workflow has been successfully executed
from GitHub source code checkout through Kubernetes
deployment and local Docker image cleanup.

The project has demonstrated automated testing,
container security controls, versioned image delivery,
rolling updates, health verification, and automatic
image rollback.
