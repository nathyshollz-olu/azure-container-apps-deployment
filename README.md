# azure-container-apps-deployment
Deployment of the Pitchigh frontend application using Azure Container Apps.

## Project Overview

The objective of this project was to deploy the Pitchigh frontend application using Azure Container Apps and make it accessible over the internet.

## Tools and Technologies

- Microsoft Azure
- Azure Container Apps
- Docker Hub
- Git
- GitHub
- Visual Studio Code

## Deployment Configuration

| Component | Configuration | Region |
|---|---|---|
| Environment | Development | N/A |
| Resource Group | rg-pitchigh-frontend | East US 2 |
| Container Apps Environment | cae-pitchigh | West US 2 |
| Container App | ca-pitchigh-frontend | West US 2 |
| Container Registry | Docker Hub | N/A |
| Ingress | External | N/A |
| Target Port | 4173 | N/A |

## Deployment Steps

### Step 1: Create a Resource Group

I created a resource group to organize and manage all the Azure resources required for the application deployment.

- Resource Group: rg-pitchigh-frontend
- Region: East US 2

![Resource Group](screenshots/rg-pitchigh-frontend-Resource-Group.png)
![Resource Group](screenshots/RG-2.png)


### Step 2: Create an Azure Container App

I navigated to Azure Container Apps and initiated the creation of a new Container App.

I selected the resource group created in the previous step and specified the application name and deployment region.

![Container App](screenshots/Container-App.png)

### Step 3: Create a Container Apps Environment

I created a new Container Apps Environment to provide a managed environment for hosting and running the containerized application.

- Environment Name: cae-pitchigh

Azure Container Apps manages the underlying infrastructure, eliminating the need to manually provision and maintain virtual machines.

### Step 4: Configure the Docker Image

I configured the Container App to pull the existing frontend Docker image from Docker Hub.

Before deployment, I inspected the Docker image layers to identify the exposed port and application startup command.

The application uses port 4173.

![Docker Image Configuration](screenshots/docker-config.png)

### Step 5: Configure Ingress

I enabled ingress to allow incoming traffic to reach the application.

The required ingress configuration was:

- Ingress: Enabled
- Ingress Traffic: Accepting traffic from anywhere
- Ingress Type: HTTP
- Target Port: 4173

External ingress allows users outside the Container Apps Environment to access the application through a browser.

![Ingress Configuration](screenshots/Ingress-Config.png)

### Step 6: Deploy the Application

After completing the configuration, I reviewed the deployment settings and deployed the application.

Azure pulled the Docker image from Docker Hub, created the container and started the application.

![Deployment Success](screenshots/Deployment-Complete.png)

### Step 7: Validate the Application

After the deployment was completed, I accessed the application using the Azure-generated HTTPS URL.

I confirmed that the frontend application was successfully accessible through a web browser.

![Running Application](screenshots/ca-frontend.png)

![Running Application](screenshots/webpage.png)