
# Full-Stack Application Deployment on Microsoft Azure

## Project Overview

This project demonstrates the deployment and configuration
of the Pitchigh application using Microsoft Azure cloud services.

The infrastructure consists of a frontend application,
a backend application, and a PostgreSQL database.

The frontend and backend are hosted using Azure Container Apps,
while Azure Database for PostgreSQL Flexible Server provides
persistent data storage.

## Project Objectives

- Deploy containerized applications using Azure Container Apps.
- Configure frontend and backend ingress.
- Provision a managed PostgreSQL database.
- Configure database authentication and network security.
- Test database connectivity.
- Establish communication between application components.
- Document the deployment process using Git and GitHub.

## Tools and Technologies

- Microsoft Azure
- Azure Container Apps
- Azure Database for PostgreSQL Flexible Server
- Docker Hub
- Azure Cloud Shell
- PostgreSQL CLI (psql)
- Visual Studio Code
- Git
- GitHub

## Deployment Configuration

| Component | Configuration |
|---|---|
| Environment | Development |
| Resource Group | rg-pitchigh-frontend |
| Region | West US 2 |
| Container Apps Environment | cae-pitchigh-frontend |
| Frontend Container App | ca-pitchigh-frontend |
| Backend Container App | pitchigh-backend |
| PostgreSQL Server | pitchigh-db |
| Database Name | pitchigh-demo-db |
| Container Registry | Docker Hub |

---

## 1. Resource Group Creation

Created a resource group in West US 2 to organize
the resources required for the application deployment.

![Resource Group](screenshots/frontend/rg-pitchigh-frontend.png)

## 2. Container Apps Environment Creation

Created a Container Apps Environment to host
the frontend and backend applications.

![Container Apps Environment](screenshots/frontend/cae-pitchigh-frontend.png)

---

## 3. Frontend Application Deployment

### Frontend Configuration

| Setting | Value |
|---|---|
| Container App | ca-pitchigh-frontend |
| Registry | Docker Hub |
| Registry Login Server | docker.io |
| Repository | conclase/pitchigh-frontend |
| Image Tag | dev-6ed1de7 |
| Image Type | Public |
| Ingress | External |
| Ingress Type | HTTP |
| Target Port | 4173 |
| Insecure Connections | Disabled |

### Step 1: Configure Frontend Container App

Configured the frontend Container App using the
existing resource group and Container Apps Environment.

![Frontend Configuration](screenshots/frontend/ca-pitchigh-frontend.png)

### Step 2: Configure Container Image

Selected the existing frontend Docker image from Docker Hub.

![Frontend Docker Image](screenshots/frontend/ca-pitchigh-frontend-2.png)

### Step 3: Configure Frontend Ingress

Enabled external HTTP ingress and configured
the target port as 4173.

![Frontend Ingress](screenshots/frontend/ca-pitchigh-frontend-ingress-3.png)

### Step 4: Validate Frontend Deployment

Accessed the frontend application using its Azure
Container App URL.

![Frontend Application](screenshots/frontend/webpage.png)

---

## 4. Backend Application Deployment

### Backend Configuration

| Setting | Value |
|---|---|
| Container App | pitchigh-backend |
| Registry | Docker Hub |
| Registry Login Server | docker.io |
| Repository | conclase/pitchighlms-backend |
| Image Tag | dev-00a5d35 |
| Image Type | Public |
| Ingress | External |
| Ingress Type | HTTP |
| Target Port | 8080 |
| Insecure Connections | Disabled |

### Step 1: Configure Backend Container App

Configured the backend application using the same
resource group and Container Apps Environment
as the frontend application.

![Backend Configuration](screenshots/backend/ca-pitchigh-backend.png)

### Step 2: Configure Backend Container Image

Selected the backend Docker image from Docker Hub.

![Backend Docker Image](screenshots/backend/ca-pitchigh-backend-2.png)

### Step 3: Configure Backend Ingress

Enabled external HTTP ingress and configured
the target port as 8080.

External ingress allows browser-based API requests
to reach the backend application.

![Backend Ingress](screenshots/backend/ca-pitchigh-backend-ingress-3.png)

Backend application health and connectivity
remain to be verified.

---

## 5. PostgreSQL Flexible Server Deployment

### Database Configuration

| Setting | Value |
|---|---|
| Server Name | pitchigh-db |
| Database Name | pitchigh-demo-db |
| Region | West US 2 |
| PostgreSQL Version | 18.6 |
| Workload Type | Dev/Test |
| Compute Tier | Burstable |
| Compute Size | Standard_B2s |
| vCores | 2 |
| RAM | 4 GiB |
| Storage | 32 GiB |
| Port | 5432 |
| Authentication | PostgreSQL and Microsoft Entra ID |
| High Availability | Disabled |
| Estimated Monthly Cost | $53.32 |

### Step 1: Configure PostgreSQL Flexible Server

Configured the server name, region, PostgreSQL version,
workload type, compute resources, and storage.

![PostgreSQL Configuration](screenshots/database/pitchigh-db.png)

### Step 2: Configure Authentication

Selected PostgreSQL and Microsoft Entra authentication
to support database access using both authentication methods.

![Database Authentication](screenshots/database/pitchigh-db-2.png)

### Step 3: Configure Initial Network Access

Temporarily enabled public network access from Azure
services to facilitate initial database connectivity testing.

![Database Networking](screenshots/database/pitchigh-db-3.png)

### Step 4: Validate PostgreSQL Deployment

Verified that the PostgreSQL Flexible Server
was successfully provisioned and its status was Ready.

![Database Deployment](screenshots/database/pitchigh-db-deployed.png)

### Step 5: Create Application Database

Created a database named pitchigh-demo-db within
the PostgreSQL Flexible Server.

![Database Creation](screenshots/database/postgrSQL-db-created.png)

### Step 6: Test Database Connectivity

Used Azure Cloud Shell and the PostgreSQL command-line
client (psql) to establish a database connection.

The connection was successful and encrypted using TLS 1.3.

The PostgreSQL client displayed a version compatibility
warning because the client and server versions were different.
This warning did not prevent the connection.

![Database Connectivity Test](screenshots/database/postgrSQL-db-tested.png)

### Step 7: Disable Public Database Access

Disabled public network access to prevent direct
database connections through the public internet.

Private network connectivity must still be configured
and verified before the backend can access the database.

![Public Access Disabled](screenshots/database/pitchigh-db-public_access-removed.png)

---


## 6. Deployment Status

- Resource group creation
- Container Apps Environment creation
- Frontend application deployment
- Frontend ingress configuration
- Backend application configuration
- Backend ingress configuration
- PostgreSQL Flexible Server deployment
- Application database creation
- Initial database connectivity testing
- Disable public database access



## Conclusion

This project demonstrates the provisioning and configuration
of cloud infrastructure for a containerized full-stack
application using Microsoft Azure.

The frontend and PostgreSQL server have been deployed,
and initial database connectivity has been successfully tested.


