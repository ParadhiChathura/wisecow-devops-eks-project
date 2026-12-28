# Wisecow DevOps Project – AWS EKS Deployment with TLS

![AWS](https://img.shields.io/badge/AWS-EKS-orange?style=flat-square&logo=amazon-aws)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?style=flat-square&logo=docker)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?style=flat-square&logo=kubernetes)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=flat-square&logo=github-actions)
![Nginx](https://img.shields.io/badge/Nginx-Reverse_Proxy-009639?style=flat-square&logo=nginx)
![TLS](https://img.shields.io/badge/TLS-HTTPS-green?style=flat-square)

## 📌 Project Overview

This project demonstrates the containerization and deployment of the **Wisecow application** on Kubernetes using Docker, Amazon Elastic Kubernetes Service (AWS EKS), and GitHub Actions.

The project implements an automated CI/CD pipeline to build and push Docker images to Docker Hub and deploy the application to an AWS EKS cluster.

It also enables secure HTTPS communication using Nginx as a reverse proxy and Kubernetes TLS Secrets.

### 🎯 Project Objectives

- Containerize the Wisecow application using Docker.
- Deploy the application on Kubernetes.
- Configure Kubernetes Deployments and Services.
- Automate Docker image building and pushing using GitHub Actions.
- Integrate AWS EKS with GitHub Actions using OpenID Connect (OIDC).
- Configure Nginx as an HTTPS reverse proxy.
- Enable TLS-based encrypted communication.

## 🏗️ Project Architecture

### Application Request Flow

```text
                 User / Browser
                       |
                       |
                  HTTPS Request
                    Port 443
                       |
                       v
                +--------------+
                |    Nginx     |
                | Reverse Proxy|
                +--------------+
                       |
                TLS Certificate
               Kubernetes Secret
                       |
                       v
              Wisecow Kubernetes
                   Service
                       |
                       v
             +------------------+
             | Wisecow Pods     |
             |  Replica 1       |
             |  Replica 2       |
             +------------------+
                       |
                       v
              Wisecow Application
                  Port 4499
                       |
                       v
                  HTTP Response
```

### CI/CD Pipeline Flow

```text
       Developer
           |
           v
     Push to GitHub
           |
           v
    GitHub Actions
           |
           v
     Build Docker Image
           |
           v
    Push Image to Docker Hub
           |
           v
    AWS Authentication
         (OIDC)
           |
           v
       AWS EKS
           |
           v
   Update Kubernetes Deployment
           |
           v
      Rollout Status Check
           |
           v
    Application Deployment
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EKS | Managed Kubernetes cluster |
| Docker | Application containerization |
| Kubernetes | Container orchestration |
| GitHub Actions | CI/CD automation |
| Docker Hub | Docker image registry |
| Nginx | HTTPS reverse proxy |
| OpenSSL | TLS certificate generation |
| Linux | Application and deployment environment |
| Git & GitHub | Source code management |

## 📂 Repository Structure

```text
wisecow-devops-eks-project/
│
├── .github/
│   └── workflows/
│       └── ci-cd.yaml
│
├── k8s/
│   ├── wisecow.yaml
│   └── nginx-tls.yaml
│
├── Dockerfile
├── wisecow.sh
├── README.md
├── LICENSE
└── Wisecow_DevOps_Project_Documentation final.pdf
```

## 🐳 1. Application Containerization

The Wisecow application is containerized using Docker.

The Dockerfile defines the application environment and installs the required dependencies.

### Application Components

- **Fortune:** Generates random quotes.
- **Cowsay:** Displays the generated quotes in a cow format.
- **Port:** 4499 for application communication.

### Docker Image

`chathura24/wisecow`

The Docker image is used by Kubernetes to create and run application containers.

## ☸️ 2. Kubernetes Deployment

The application is deployed on Kubernetes using AWS EKS.

The Kubernetes manifest `k8s/wisecow.yaml` defines the following resources:

| Resource | Configuration |
|---|---|
| Namespace | wisecow |
| Deployment | wisecow-deployment |
| Replicas | 2 |
| Container Port | 4499 |
| Service | wisecow-service |

### Deploy the Application

```bash
kubectl apply -f k8s/wisecow.yaml
```

### Verify Kubernetes Resources

Check running pods:

```bash
kubectl get pods -n wisecow
```

Check deployments:

```bash
kubectl get deployments -n wisecow
```

Check services:

```bash
kubectl get services -n wisecow
```

## ⚙️ 3. GitHub Actions CI/CD Pipeline

GitHub Actions automates the Docker image build and deployment workflow.

### Pipeline Workflow

1. Developer pushes code changes to the GitHub repository.
2. GitHub Actions workflow is triggered.
3. Docker image is built using the Dockerfile.
4. Docker image is pushed to Docker Hub.
5. GitHub Actions authenticates with AWS using OIDC.
6. The workflow connects to the AWS EKS cluster.
7. Kubernetes deployment is updated with the latest Docker image.
8. Kubernetes rollout status is verified.

### GitHub Repository Secrets

Configure the following secrets under:

**GitHub Repository → Settings → Secrets and variables → Actions**

| Secret | Description |
|---|---|
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_TOKEN` | Docker Hub access token |

### AWS Configuration

The AWS deployment stage requires:

- Configured GitHub OIDC identity provider in AWS IAM.
- IAM role with the required permissions.
- Active AWS EKS cluster.
- Appropriate Kubernetes access permissions.

**Note:** The EKS deployment stage requires an existing and accessible cluster. If the cluster has been deleted or is unavailable, the Docker image build and push stages may succeed, but deployment cannot complete.

## 🔐 4. HTTPS Configuration Using Nginx and TLS

Nginx is configured as a reverse proxy to enable HTTPS communication with the Wisecow application.

### Nginx Configuration Resources

The `k8s/nginx-tls.yaml` manifest contains:

| Resource | Name |
|---|---|
| ConfigMap | wisecow-nginx-config |
| Deployment | wisecow-nginx |
| Service | wisecow-https-service |

Nginx listens on port `443` and forwards incoming requests to the internal Wisecow Kubernetes Service on port `4499`.

### Step 1: Generate a Self-Signed TLS Certificate

Install OpenSSL if it is not already installed.

Generate the certificate and private key:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout tls.key -out tls.crt \
-subj "/CN=localhost" \
-addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

This generates:

- `tls.crt` – TLS certificate.
- `tls.key` – Private key.

### Step 2: Create Kubernetes Namespace

```bash
kubectl create namespace wisecow
```

If the namespace already exists, this command may report an error; you can continue.

### Step 3: Create Kubernetes TLS Secret

```bash
kubectl create secret tls wisecow-tls-secret \
--cert=tls.crt \
--key=tls.key \
-n wisecow
```

The TLS certificate and private key are stored in the Kubernetes Secret.

### Step 4: Deploy Nginx TLS Configuration

```bash
kubectl apply -f k8s/nginx-tls.yaml
```

### Step 5: Verify Nginx Resources

```bash
kubectl get pods,services,configmaps,secrets -n wisecow
```

### Step 6: Test HTTPS Communication

Start port forwarding:

```bash
kubectl port-forward svc/wisecow-https-service 4502:443 -n wisecow
```

Open another terminal and execute:

```bash
curl -k https://127.0.0.1:4502
```

The `-k` option skips certificate trust validation.

This test demonstrates HTTPS communication using a self-signed certificate. It does not establish public internet access or a publicly trusted production certificate.

## 🛡️ 5. Security Considerations

Security practices considered in this project:

- TLS private keys must never be committed to GitHub.
- Kubernetes TLS Secrets are used to store certificate and private key data.
- GitHub Actions uses OIDC for AWS authentication.
- Docker Hub credentials are stored as GitHub repository secrets.
- Self-signed certificates are intended for testing environments.
- Production environments should use trusted TLS certificates.
- AWS IAM permissions should follow the principle of least privilege.
- Kubernetes access should be restricted to authorized users and workloads.

## 📚 6. Key Learning Outcomes

Through this project, I gained practical experience in:

- Docker image creation and containerization.
- Kubernetes Deployments, Pods, Services, and Secrets.
- AWS EKS cluster integration.
- CI/CD automation using GitHub Actions.
- Docker Hub image management.
- AWS IAM and OIDC authentication concepts.
- Nginx reverse proxy configuration.
- TLS certificate generation and HTTPS communication.
- Linux command-line operations and troubleshooting.

## 📄 7. Project Documentation

For a detailed explanation of the project, including architecture, implementation, configuration steps, deployment workflow, and security considerations, refer to the complete project documentation.

**[📥 View / Download Wisecow DevOps Project Documentation (PDF)](Wisecow_DevOps_Project_Documentation%20final.pdf)**

## 🏁 8. Conclusion

This project demonstrates the practical implementation of DevOps concepts using Docker, Kubernetes, AWS EKS, GitHub Actions, and Nginx.

It covers application containerization, Kubernetes deployment, automated CI/CD workflows, AWS authentication using OIDC, and TLS-based HTTPS communication.

The project provided valuable hands-on experience in cloud infrastructure, container orchestration, deployment automation, and application security.

## 👨‍💻 Author

**Paradhi Chathura**

GitHub: [@ParadhiChathura](https://github.com/ParadhiChathura)

---

⭐ If you find this project useful, consider giving the repository a star.
