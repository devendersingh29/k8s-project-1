# k8s-project-1

### Project Overview
This project demonstrates the deployment of a sample microservices application on **Kubernetes (EKS/Minikube)**. It includes containerization using Docker, CI/CD automation, and monitoring.

### Tech Stack
- AWS (EC2, VPC, S3, IAM)
- Docker
- Kubernetes (EKS)
- Helm
- Jenkins / GitHub Actions
- Terraform
- Prometheus & Grafana
- Bash/Linux

### Features
- End-to-end CI/CD pipeline integration
- Containerized application deployment on Kubernetes
- Infrastructure provisioning using Terraform
- Monitoring and alerting using Prometheus & Grafana
- Multi-environment deployments (dev/staging/prod)

### Setup Instructions
1. Clone the repository:  
   ```bash
   git clone https://github.com/devendersingh29/k8s-project-1.git

   docker build -t <image_name> .

   kubectl apply -f manifests/
