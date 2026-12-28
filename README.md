# Wisecow DevOps Project - AWS EKS Deployment with TLS

## 1. Project Overview

This project demonstrates how to containerize and deploy the Wisecow application on Kubernetes using Docker, Amazon EKS, and GitHub Actions.

The project also implements HTTPS communication using Nginx as a reverse proxy and a Kubernetes TLS Secret.

### Project Objectives

- Create a Docker image for the Wisecow application.
- Deploy the application on Kubernetes.
- Expose the application using a Kubernetes Service.
- Automate Docker image build and push using GitHub Actions.
- Enable secure HTTPS communication using Nginx and TLS.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| AWS EKS | Kubernetes cluster |
| Docker | Application containerization |
| Kubernetes | Application orchestration |
| GitHub Actions | CI/CD automation |
| Docker Hub | Docker image registry |
| Nginx | HTTPS reverse proxy |
| OpenSSL | Self-signed TLS certificate generation |
| Linux | Application and deployment environment |

## 3. Project Architecture

The application request flow:

1. The user sends an HTTPS request.
2. Nginx receives the HTTPS request on port 443.
3. Nginx uses the TLS certificate stored in a Kubernetes Secret.
4. Nginx forwards the request to the Wisecow Kubernetes Service.
5. The Wisecow application processes the request on port 4499.
6. The response is returned through Nginx to the user.

**Request Flow:**

Browser → HTTPS → Nginx → Wisecow Service → Wisecow Application

## 4. Repository Structure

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
└── LICENSE
```

## 5. Application Containerization

The Dockerfile is used to build a Docker image for the Wisecow application.

The application uses:
- Fortune to generate random quotes.
- Cowsay to display the quotes in a cow format.
- Port 4499 to listen for incoming HTTP requests.

Docker image:

`chathura24/wisecow`

## 6. Kubernetes Deployment

The `k8s/wisecow.yaml` manifest contains:

- Namespace: `wisecow`
- Deployment: `wisecow-deployment`
- Replicas: 2
- Container port: 4499
- Service: `wisecow-service`

The Kubernetes Service provides internal communication to the Wisecow application.

Deploy the application:

```bash
kubectl apply -f k8s/wisecow.yaml
```

Verify the resources:

```bash
kubectl get pods -n wisecow
kubectl get deployments -n wisecow
kubectl get services -n wisecow
```

## 7. GitHub Actions CI/CD Pipeline

The GitHub Actions workflow automates Docker image creation and deployment.

### Pipeline Workflow

1. Developer pushes code changes to the main branch.
2. GitHub Actions workflow is triggered.
3. Docker image is built.
4. Docker image is pushed to Docker Hub.
5. The workflow connects to AWS using GitHub OIDC.
6. It updates the Kubernetes deployment with the newly created image.
7. Kubernetes rollout status is checked.

### Required GitHub Configuration

Configure the following repository secrets:

- `DOCKER_USERNAME`
- `DOCKER_TOKEN`

The AWS deployment stage also requires the configured GitHub OIDC identity provider, IAM role, and an active EKS cluster with the required permissions.

**Note:** The EKS deployment stage requires the EKS cluster to exist and be accessible. If the cluster has been deleted, the image build and push stages may work, but deployment cannot complete.

## 8. TLS Configuration Using Nginx

Nginx is used as a reverse proxy to enable HTTPS communication.

The `k8s/nginx-tls.yaml` manifest contains:

- ConfigMap: `wisecow-nginx-config`
- Deployment: `wisecow-nginx`
- Service: `wisecow-https-service`

Nginx listens on port 443 and forwards requests to the internal Wisecow Service on port 4499.

### Step 1: Generate a Self-Signed TLS Certificate

Install OpenSSL if it is not already installed.

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout tls.key -out tls.crt \
-subj "/CN=localhost" \
-addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

This creates:
- `tls.crt` - TLS certificate
- `tls.key` - Private key

### Step 2: Create Kubernetes TLS Secret

Create the namespace if it does not already exist:

```bash
kubectl create namespace wisecow
```

Create the TLS Secret:

```bash
kubectl create secret tls wisecow-tls-secret \
--cert=tls.crt \
--key=tls.key \
-n wisecow
```

### Step 3: Deploy Nginx TLS Configuration

```bash
kubectl apply -f k8s/nginx-tls.yaml
```

### Step 4: Verify Nginx Resources

```bash
kubectl get pods,services,configmaps,secrets -n wisecow
```

### Step 5: Test HTTPS Communication

For local testing, use port forwarding:

```bash
kubectl port-forward svc/wisecow-https-service 4502:443 -n wisecow
```

Open another terminal and run:

```bash
curl -k https://127.0.0.1:4502
```

The `-k` option skips certificate trust validation. This test demonstrates HTTPS communication with a self-signed certificate; it does not establish public internet access or a trusted production certificate.

## 9. Security Considerations

- TLS private keys must not be committed to GitHub.
- Kubernetes TLS Secrets are used to store certificate and private key data.
- GitHub Actions uses OIDC for AWS authentication.
- Docker Hub credentials must be stored as GitHub repository secrets.
- Self-signed certificates are suitable for testing, not public production use.
- For production, use a trusted certificate and a properly configured external endpoint.

## 10. Conclusion

This project demonstrates the practical implementation of DevOps concepts using Docker, Kubernetes, AWS EKS, GitHub Actions, and Nginx.

It covers application containerization, Kubernetes deployment, CI/CD automation, and TLS-based HTTPS communication.

The project helped develop hands-on experience with containerization, orchestration, automation, and application security.
