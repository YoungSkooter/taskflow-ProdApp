# TaskFlow

**A containerized, cloud-native task management application built with a modern full-stack architecture and deployed on AWS Kubernetes.**

TaskFlow is a full-stack application designed to demonstrate modern application development, containerization, cloud infrastructure provisioning, Kubernetes orchestration, GitOps-based deployments, and observability.

The project combines a React frontend, Node.js backend, PostgreSQL database and Redis caching into a containerized application deployed to Amazon Elastic Kubernetes Service (EKS).

## Architecture

```text
                   Users
                     |
                     v
                NGINX Ingress
                     |
              +------+------+
              |             |
              v             v
          Frontend       Backend API
        (React/Vite)     (Express.js)
                            |
                +-----------+
                |           |           
                v           v           
             PostgreSQL   Redis      
             Database     Cache      
```

## Technology Stack

| Category | Technology |
|---|---|
| Frontend | React, Vite |
| Backend | Node.js, Express.js |
| Database | PostgreSQL |
| Caching | Redis |
| Containers | Docker |
| Cloud | AWS |
| Infrastructure as Code | Terraform |
| Container Orchestration | Kubernetes |
| Managed Kubernetes | Amazon EKS |
| GitOps | Argo CD |
| Ingress | NGINX |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Logging | Loki, Promtail |

## Infrastructure & Deployment

TaskFlow uses AWS infrastructure provisioned through Terraform.

### AWS Infrastructure

- Amazon EKS managed Kubernetes cluster.
- Kubernetes version 1.32.
- AWS region: `us-east-2`.
- Two worker nodes running in private subnets.
- Public subnets available for ingress infrastructure.
- VPC networking with public and private subnet separation.
- IAM and OIDC integration for Kubernetes workload identity.

### Kubernetes

The application is deployed using Kubernetes manifests.

The Kubernetes configuration covers:

- Frontend Deployment and Service.
- Backend Deployment and Service.
- Application configuration through ConfigMaps and Secrets.
- Ingress routing.
- Namespace isolation.

The NGINX Ingress configuration routes traffic as follows:

| Path | Destination |
|---|---|
| `/` | Frontend Service |
| `/api` | Backend Service |

### GitOps with Argo CD

TaskFlow uses a separate GitOps repository:

**[taskflow-k8s](https://github.com/YoungSkooter/taskflow-k8s)**

The deployment workflow follows this process:

1. Application changes are pushed to the main repository.
2. Docker images are built and published.
3. Kubernetes image references are updated.
4. Updated manifests are committed to the Kubernetes repository.
5. Argo CD detects repository changes.
6. Argo CD synchronizes the desired configuration with the EKS cluster.

This approach separates application development from deployment configuration and establishes a GitOps-based delivery workflow.

## Monitoring & Observability

TaskFlow includes a monitoring and logging stack deployed within a dedicated Kubernetes monitoring namespace.

| Component | Responsibility |
|---|---|
| Prometheus | Metrics collection |
| Grafana | Metrics visualization and dashboards |
| Loki | Log aggregation |
| Promtail | Log collection and forwarding |

The monitoring stack provides visibility into application and Kubernetes infrastructure behavior.

## Repository Structure

The project is organized into two repositories:

**Application Repository**

`YoungSkooter/taskflow-ProdApp`

Contains the frontend, backend, application dependencies, and Docker-related configuration.

**Infrastructure & GitOps Repository**

`YoungSkooter/taskflow-infra` & `YoungSkooter/taskflow-k8s`

Contains Kubernetes deployment configuration, services, ingress, and application configuration manifests.

## Key Engineering Areas

This project demonstrates practical experience with:

- Full-stack application development.
- REST API development.
- Containerization and Docker workflows.
- PostgreSQL database integration.
- Redis caching.
- RabbitMQ messaging.
- AWS cloud infrastructure.
- Terraform infrastructure provisioning.
- Kubernetes deployments and service discovery.
- GitOps workflows with Argo CD.
- CI/CD automation.
- Prometheus-based monitoring.
- Centralized logging with Loki.
- Grafana dashboards and observability.

## Project Goals

TaskFlow serves as a practical environment for exploring how modern applications are developed, packaged, deployed, monitored, and maintained in cloud-native environments.

Future improvements include:

- User authentication and authorization.
- Role-based access control (RBAC).
- Improved application security.
- Expanded monitoring and alerting.
- More resilient deployment workflows.
- Improved application observability.

---

Built as a hands-on cloud-native engineering project exploring full-stack development, DevOps, AWS, Kubernetes, GitOps, and observability.