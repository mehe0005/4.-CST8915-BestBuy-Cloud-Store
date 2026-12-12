# Best Buy Cloud-Native Store

## Project Overview

This project modernizes a retail ordering system using Azure cloud services. Customers place orders through the Store Front, employees manage orders through the Store Admin, and orders are processed asynchronously using Azure Service Bus and stored in Azure Cosmos DB.

The application is containerized and deployed to Azure Kubernetes Service (AKS).

## Architecture

```mermaid
flowchart TD
    A[Customer] --> B[Store Front]
    B --> C[Order Service]
    C --> D[Azure Service Bus]
    D --> E[Makeline Service]
    E --> F[Azure Cosmos DB]

    G[Employee] --> H[Store Admin]
    H --> E

    F --> I[Power BI Analytics]
```

## Azure Services

| Service | Purpose |
|---|---|
| Azure Kubernetes Service (AKS) | Runs the application containers |
| Azure Service Bus | Transfers orders between services |
| Azure Cosmos DB | Stores orders and order status |
| Microsoft Entra Workload Identity | Provides secure access to Azure resources |
| Power BI Desktop | Analyzes order data |
| Docker Hub | Stores container images |
| GitHub Actions | Builds and deploys application components |

## Application Components

Each component has its own source repository, Docker Hub image, and GitHub Actions workflow.

| Component | Source Code | Docker Image | GitHub Actions |
|---|---|---|---|
| Store Front | [GitHub](https://github.com/mehe0005/bestbuy-store-front) | [Docker Hub](https://hub.docker.com/r/naoltm/bestbuy-store-front) | [Actions](https://github.com/mehe0005/bestbuy-store-front/actions) |
| Store Admin | [GitHub](https://github.com/mehe0005/bestbuy-store-admin) | [Docker Hub](https://hub.docker.com/r/naoltm/bestbuy-store-admin) | [Actions](https://github.com/mehe0005/bestbuy-store-admin/actions) |
| Order Service | [GitHub](https://github.com/mehe0005/bestbuy-order-service) | [Docker Hub](https://hub.docker.com/r/naoltm/bestbuy-order-service) | [Actions](https://github.com/mehe0005/bestbuy-order-service/actions) |
| Product Service | [GitHub](https://github.com/mehe0005/bestbuy-product-service) | [Docker Hub](https://hub.docker.com/r/naoltm/bestbuy-product-service) | [Actions](https://github.com/mehe0005/bestbuy-product-service/actions) |
| Makeline Service | [GitHub](https://github.com/mehe0005/bestbuy-makeline-service) | [Docker Hub](https://hub.docker.com/r/naoltm/bestbuy-makeline-service) | [Actions](https://github.com/mehe0005/bestbuy-makeline-service/actions) |

## Business Analytics

**Manager Question: What is the average order value?**

Power BI connects to the Azure Cosmos DB orders container and calculates the total value of each order using item quantities and prices.

Power Query custom column:

```powerquery
List.Sum(List.Transform([items], each [quantity] * [price]))
```

DAX measure:

```DAX
Average Order Value = AVERAGE(orders[OrderTotal])
```

A card visual displays the average order value. Another card displays the number of orders included in the analysis.

The dashboard uses actual order data stored in Cosmos DB. Refresh Power BI after placing new orders to update the results.

## Deployment

### Azure Resources

| Resource | Name |
|---|---|
| Resource Group | `rg-bestbuy-cst8915` |
| AKS Cluster | `aks-bestbuy-cst8915` |
| Region | Belgium Central |
| Service Bus Namespace | `bestbuy-orders-31568` |
| Service Bus Queue | `orders` |
| Cosmos DB Account | `bestbuy-cosmos-73282` |
| Cosmos DB Database | `bestbuy` |
| Cosmos DB Container | `orders` |

### Prerequisites

- Azure CLI
- kubectl
- Access to the Azure subscription and AKS cluster

### Deploying to AKS

Log in to Azure and connect to the AKS cluster:

```powershell
az login
az aks get-credentials --resource-group rg-bestbuy-cst8915 --name aks-bestbuy-cst8915
```

Apply the Kubernetes configuration:

```powershell
kubectl apply -f "Deployment Files/config-maps.yaml"
kubectl apply -f "Deployment Files/bestbuy-deployment.yaml"
```

Check the deployments:

```powershell
kubectl get pods
kubectl get services
```

### Application Access

Store Front:

http://9.160.179.123

To access Store Admin locally:

```powershell
kubectl port-forward service/store-admin 8081:80
```

Then open:

http://localhost:8081

### Configuration and Security

Kubernetes ConfigMaps store non-sensitive application configuration.

Azure Workload Identity allows the Order Service and Makeline Service to access Azure Service Bus and Cosmos DB without storing Azure credentials in application code.

Sensitive configuration must not be committed to GitHub. The `secrets.example.yaml` file is provided as a reference.

## CI/CD

GitHub Actions is configured separately for all five application components.

Each workflow:

1. Builds the Docker image.
2. Pushes the image to Docker Hub.
3. Updates the corresponding AKS deployment.
4. Checks that the deployment rollout succeeds.

All five GitHub Actions workflows completed successfully.

## Pricing Estimate

The following is an approximate monthly planning estimate in CAD, before student credits. These are estimates, not confirmed Azure charges.

| Resource | Estimated Monthly Cost (CAD) |
|---|---:|
| AKS worker node (Standard_D4s_v4) | $230 |
| Managed OS disk (assumed 128 GB Standard SSD) | $14 |
| AKS control plane (Free tier) | $0 |
| Load Balancer and public IP | $30 |
| Service Bus Standard | $14 |
| Cosmos DB (Free Tier, if eligible) | $0 |
| Power BI Desktop | $0 |
| Docker Hub | $0 |
| **Estimated Total** | **$288** |

### Pricing Assumptions

- Azure region: Belgium Central.
- One AKS worker node running 730 hours per month.
- AKS Free tier control plane.
- Service Bus Standard tier.
- Cosmos DB Free Tier is assumed to be available and within its limits.
- Disk and networking costs are estimates.
- Estimate assumes approximately 10,000 orders per month.
- Taxes, support, data transfer, and costs outside the listed resources are excluded.
- Power BI Desktop is free.

Pricing references:

- [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/)
- [Azure Virtual Machines Pricing](https://azure.microsoft.com/pricing/details/virtual-machines/)
- [Azure Managed Disks Pricing](https://azure.microsoft.com/pricing/details/managed-disks/)
- [Azure Kubernetes Service Pricing](https://azure.microsoft.com/pricing/details/kubernetes-service/)
- [Azure Service Bus Pricing](https://azure.microsoft.com/pricing/details/service-bus/)
- [Azure Cosmos DB Pricing](https://azure.microsoft.com/pricing/details/cosmos-db/)

## Design Decisions

AKS was selected to run the independently deployable application components.

Azure Service Bus provides asynchronous communication between the Order and Makeline services.

Cosmos DB stores order data without requiring a self-managed database server.

Workload Identity provides secure access to Azure resources without storing credentials in application code.

Docker Hub stores container images, while GitHub Actions automates building and deployment.

## Starter Code and Changes

The project uses the instructor-provided Best Buy store starter application.

Changes include:

- Replaced RabbitMQ with Azure Service Bus.
- Replaced MongoDB with Azure Cosmos DB.
- Configured Azure Workload Identity.
- Created Kubernetes deployment and configuration files.
- Added GitHub Actions workflows for all five components.
- Added Power BI analytics using order data from Cosmos DB.

## Troubleshooting

Issues addressed during development:

- Configured Azure Workload Identity to access Azure resources.
- Fixed a Makeline API timeout so order data could be retrieved.
- Rebuilt and redeployed containers after application changes.
- Verified that orders could be created, displayed, and completed.

## Demo Video

[Insert YouTube demo video link here.]

## AI Disclosure

AI tools were used to assist with troubleshooting, understanding Azure services, and preparing documentation and the README.
