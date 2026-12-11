# Tech Challenge - FIAP Cloud Games - 10NETT - Group 30 - Phase 2

![Build & Tests](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-payments/actions/workflows/build-and-test.yml/badge.svg)
[![Version](https://img.shields.io/github/v/tag/FIAP-10NETT-Grupo-30/cloud-games-fase-2-payments?label=version&sort=semver)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-payments/tags)

## Payments Microservice (PaymentsWorker)

This repository contains the **Payments Microservice** of the FIAP Cloud Games application, responsible for processing payments, generating payment links, processing refunds, and notifying other services about transaction statuses in the event-driven microservices architecture.

---

## Table of Contents 📝

- Documents
  - [Phase 2 TC Instructions (Orchestration Repository)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration/blob/main/docs/TC-NETT-FASE-2.md)
  - [Collaboration Process (Orchestration Repository)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration/blob/main/docs/PROCESSO-COLABORACAO.md)
  - [Flows (Orchestration Repository)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration/blob/main/docs/Fluxos/README.md)
  - [Kubernetes](./k8s/README.md)
- [About this Microservice](#sobre-este-microsservico)
  - [Responsibilities](#responsabilidades)
  - [Integration Flows](#fluxos-de-integracao)
- [How to run the project](#como-rodar-o-projeto)
  - [Prerequisites](#pre-requisitos)
  - [Running locally with Docker Compose](#executando-localmente-com-docker-compose)
  - [Running locally with .NET](#executando-localmente-com-net)
  - [Kubernetes Deployment](#deploy-no-kubernetes)
- [Folder Structure](#estrutura-de-pastas)
- [Project Architecture](#arquitetura-do-projeto)
- [Environment Variables](#variaveis-de-ambiente)

---

<a id="sobre-este-microsservico"></a>
## About this Microservice 🎯

<a id="responsabilidades"></a>
### Responsibilities

The **Payments Microservice** is responsible for:

- ✅ **Payment Link Generation**: Creates unique payment links after receiving orders through a command
- ✅ **Callback Processing**: Receives callbacks from the simulated payment gateway through a webhook
- ✅ **Transaction Management**: Stores and manages the history of all payment transactions
- ✅ **Refund Processing**: Processes order refund requests through a command
- ✅ **Catalog Integration**: Consumes commands and publishes events for the Catalog service
- ✅ **Notifications Integration**: Publishes events for the Notifications service
- ✅ **Gateway Simulation**: Provides a REST endpoint to simulate payment approval/rejection callbacks
- ✅ **REST API with Swagger**: Exposes interactive API documentation for the webhook endpoint

<a id="fluxos-de-integracao"></a>
### Integration Flows

#### 1️⃣ Payment Initiation Flow

```mermaid
sequenceDiagram
    participant CatalogAPI
    participant RabbitMQ
    participant PaymentsWorker
    participant NotificationsWorker

    CatalogAPI->>RabbitMQ: Send InitiatePaymentCommand
    RabbitMQ->>PaymentsWorker:  Consume InitiatePaymentCommand
    PaymentsWorker->>PaymentsWorker:  Create Payment
    PaymentsWorker->>PaymentsWorker: Generate Payment Link
    PaymentsWorker->>RabbitMQ: Publish PaymentLinkGeneratedEvent
    RabbitMQ->>CatalogAPI: Consume PaymentLinkGeneratedEvent
    RabbitMQ->>NotificationsWorker: Consume PaymentLinkGeneratedEvent
```

**Command Consumed:**
- **Queue**: `payments.commands`
- **Command**: `InitiatePaymentCommand`
- **Data**: `OrderId`, `Amount`, `UserId`, `UserEmail`
- **Action**:  Creates a payment transaction and generates a unique link

**Event Published:**
- **Queue**: `catalog.events` and `notifications.events`
- **Event**: `PaymentLinkGeneratedEvent`
- **Data**: `OrderId`, `UserEmail`, `PaymentTransactionId`, `PaymentLinkUrl`

#### 2️⃣ Payment Processing Flow

```mermaid
sequenceDiagram
    participant User
    participant PaymentGateway
    participant PaymentsWorker
    participant RabbitMQ
    participant CatalogAPI
    participant NotificationsWorker

    User->>PaymentGateway: Opens Payment Link
    PaymentGateway->>PaymentGateway: Process Payment
    PaymentGateway->>PaymentsWorker: POST /api/webhooks/gateway-notification (callback)
    alt Payment Approved
        PaymentsWorker->>PaymentsWorker: Update Status → Succeeded
        PaymentsWorker->>RabbitMQ: Publish PaymentSucceededEvent
        RabbitMQ->>CatalogAPI: Consume PaymentSucceededEvent
        RabbitMQ->>NotificationsWorker: Consume PaymentSucceededEvent
    else Payment Declined or Cancelled
        PaymentsWorker->>PaymentsWorker: Update Status → Failed/Cancelled
        PaymentsWorker->>RabbitMQ: Publish PaymentFailedEvent
        RabbitMQ->>CatalogAPI: Consume PaymentFailedEvent
        RabbitMQ->>NotificationsWorker: Consume PaymentFailedEvent
    end
```

**Webhook Endpoint:**
- **URL**: `POST /api/webhooks/gateway-notification`
- **Authentication**: Header `X-WEBHOOK-API-KEY` (configured through `PaymentSettings:WebhookApiKey`)
- **Payload**: `PaymentGatewayCallbackDto` with `PaymentTransactionId` and `Status` (success, cancelled, failed)
- **Action**: Updates the payment status and publishes the corresponding event

**Events Published:**

**Success:**
- **Queue**: `catalog.events` and `notifications.events`
- **Event**: `PaymentSucceededEvent`
- **Data**: `OrderId`, `UserEmail`, `PaymentTransactionId`, `ProcessedAt`

**Failure:**
- **Queue**: `catalog.events` and `notifications.events`
- **Event**: `PaymentFailedEvent`
- **Data**: `OrderId`, `UserEmail`, `FailedReason`

#### 3️⃣ Payment Refund Flow

```mermaid
sequenceDiagram
    participant CatalogAPI
    participant RabbitMQ
    participant PaymentsWorker
    participant NotificationsWorker

    CatalogAPI->>RabbitMQ: Send RefundPaymentCommand
    RabbitMQ->>PaymentsWorker: Consume RefundPaymentCommand
    PaymentsWorker->>PaymentsWorker:  Validate Transaction
    alt Refund Successful
        PaymentsWorker->>PaymentsWorker: Update Status → Refunded
        PaymentsWorker->>RabbitMQ:  Publish PaymentRefundedEvent
        RabbitMQ->>CatalogAPI: Consume PaymentRefundedEvent
        RabbitMQ->>NotificationsWorker: Consume PaymentRefundedEvent
    else Refund Failed
        PaymentsWorker->>PaymentsWorker:  Record Failure
        PaymentsWorker->>RabbitMQ:  Publish PaymentFailedEvent
        RabbitMQ->>CatalogAPI:  Consume PaymentFailedEvent
    end
```

**Command Consumed:**
- **Queue**: `payments.commands`
- **Command**: `RefundPaymentCommand`
- **Data**: `OrderId`, `UserId`, `Reason`
- **Action**: Processes the refund and updates the transaction status

**Events Published:**

**Success:**
- **Queue**: `catalog.events` and `notifications.events`
- **Event**: `PaymentRefundedEvent`
- **Data**: `OrderId`, `UserEmail`, `RefundedAt`

**Failure:**
- **Queue**: `catalog.events` and `notifications.events`
- **Event**: `PaymentFailedEvent`
- **Data**: `OrderId`, `UserEmail`, `FailedReason`

---

### Summary of Consumed Commands

| Command | Action in Payments | Consumer |
|---------|------------------|----------|
| `InitiatePaymentCommand` | Creates a transaction and generates a payment link | `InitiatePaymentConsumer` |
| `RefundPaymentCommand` | Processes the transaction refund | `RefundPaymentConsumer` |

### Summary of Published Events

| Event | Destination | Data |
|--------|---------|-------|
| `PaymentLinkGeneratedEvent` | Catalog, Notifications | OrderId, UserEmail, PaymentTransactionId, PaymentLinkUrl |
| `PaymentSucceededEvent` | Catalog, Notifications | OrderId, UserEmail, PaymentTransactionId, ProcessedAt |
| `PaymentFailedEvent` | Catalog, Notifications | OrderId, UserEmail, FailedReason |
| `PaymentRefundedEvent` | Catalog, Notifications | OrderId, UserEmail, RefundedAt |

---

<a id="como-rodar-o-projeto"></a>
## How to run the project ▶️

<a id="pre-requisitos"></a>
### Prerequisites ⚙️

- [Git](https://git-scm.com/downloads) installed on your machine
- [Docker Desktop](https://www.docker.com/get-started) installed and running
- [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) or later (for local execution without Docker)
- [DBeaver](https://dbeaver.io/download/) or another SQL Server-compatible database client

<a id="executando-localmente-com-docker-compose"></a>
### Running locally with Docker Compose ⚡

**The recommended way to run the full application is through the [Orchestration Repository](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration)**, which contains all required docker-compose files and scripts. 

See the [Docker Compose execution guide](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration/blob/main/docs/Compose/README.md) in the orchestration repository. 

<a id="executando-localmente-com-net"></a>
### Running locally with .NET 🔧

For local development without Docker: 

1. Clone the repository: 
   ```bash
   git clone https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-payments.git
   cd cloud-games-fase-2-payments
   ```

2. Restore the .NET tools:
   ```bash
   dotnet tool restore
   ```

3. Configure User Secrets: 
   ```bash
   cd src/Fiap.CloudGames.Worker
   dotnet user-secrets init
   
   # Configure the required secrets
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost,1433;Database=CloudGamesPayments;User Id=sa;Password=SuaSenha;TrustServerCertificate=True;"
   dotnet user-secrets set "RabbitMq:HostName" "localhost"
   dotnet user-secrets set "RabbitMq:UserName" "guest"
   dotnet user-secrets set "RabbitMq:Password" "guest"
   dotnet user-secrets set "PaymentSettings:WebhookApiKey" "your-local-api-key-for-testing"
   ```

4. Ensure the infrastructure is running:
   ```bash
   cd ../../cloud-games-fase-2-orchestration
   docker-compose -f docker-compose.infra.yaml up -d
   ```

5. Apply database migrations:
   ```bash
   cd ../cloud-games-fase-2-payments
   dotnet ef database update --project src/Fiap.CloudGames.Infrastructure --startup-project src/Fiap.CloudGames.Worker --context AppDbContext
   ```

6. Run the application:
   ```bash
   dotnet run --project src/Fiap.CloudGames.Worker
   ```

7. Check the logs and access the API:
   - **Swagger UI**: `http://localhost:5000/swagger` or `http://localhost:5001/swagger` (HTTPS)
   - **OpenAPI JSON**: `http://localhost:5000/swagger/v1/swagger.json`
   - Monitor console logs to check message consumption
   - Open RabbitMQ Management at `http://localhost:15672` to view the queues
   - **Webhook endpoint**: `POST /api/webhooks/gateway-notification` (requires the `X-WEBHOOK-API-KEY` header)
   
   > **Note**: Swagger is available only in the development environment. The default HTTP port is 5000, but it may vary. Check the console output when starting the application to confirm the correct port.

<a id="deploy-no-kubernetes"></a>
### Kubernetes Deployment ☸️

See the [Kubernetes documentation](./k8s/README.md) for detailed instructions. 

Command summary: 

```bash
# Build the Docker image
docker build -t cloud-games-payments-svc:latest .

# Apply the manifests
kubectl apply -f k8s/fcg-apps-namespace.yaml
kubectl apply -f k8s/externalnames-service.yaml
kubectl apply -f k8s/payments-secret.yaml
kubectl apply -f k8s/payments-configmap.yaml
kubectl apply -f k8s/payments-service.yaml
kubectl apply -f k8s/payments-deployment.yaml

# Check the status
kubectl get pods -n fcg-apps
kubectl get services -n fcg-apps

# Check logs
kubectl logs deployment/payments-deployment -n fcg-apps -f
```

**Accessing Swagger in Kubernetes:**

```bash
# Get the assigned NodePort (default: 30082)
kubectl get service payments-service -n fcg-apps

# Access through a browser (replace <NODE-IP> with your node’s IP)
# Swagger UI: http://<NODE-IP>:30082/swagger
# Local example: http://localhost:30082/swagger
```

---

<a id="estrutura-de-pastas"></a>
## Folder Structure 📁

```
├── .config/
│   └── dotnet-tools.json              # .NET CLI tool settings (EF Core)
│
├── k8s/                                # Kubernetes manifests
│   ├── templates/                      # Sample templates for secrets
│   ├── fcg-apps-namespace.yaml         # Kubernetes namespace
│   ├── externalnames-service.yaml      # ExternalNames for SQL Server, RabbitMQ, and Loki
│   ├── payments-secret.yaml            # Secrets (not committed - use the template)
│   ├── payments-configmap.yaml         # ConfigMaps with non-sensitive settings
│   ├── payments-service.yaml           # Kubernetes Service (NodePort)
│   ├── payments-deployment.yaml        # Kubernetes Deployment
│   └── README.md                       # Detailed Kubernetes documentation
│
├── src/
│   ├── Fiap.CloudGames.Worker/        # Worker layer (Background Service + Web API)
│   │   ├── Program.cs                  # Application entry point
│   │   └── appsettings.json            # Application settings
│   │
│   ├── Fiap.CloudGames.Application/   # Application services and use cases
│   │   └── Payments/                   # Payments context
│   │       ├── Services/               # Business services
│   │       ├── Consumers/              # Command consumers
│   │       ├── Events/                 # Published event definitions
│   │       └── Commands/               # Consumed command definitions
│   │
│   ├── Fiap.CloudGames.Domain/        # Entities, Value Objects, Enums, and Interfaces
│   │   └── Payments/
│   │       ├── Entities/               # Payment
│   │       ├── Enums/                  # PaymentStatus
│   │       ├── Repositories/           # IPaymentRepository
│   │       └── Contracts/              # IPaymentGateway
│   │
│   └── Fiap.CloudGames.Infrastructure/ # Persistence implementations and integrations
│       ├── Persistence/                # EF Core, Migrations, Repositories
│       │   ├── EntityConfigurations/   # EF Core configurations
│       │   ├── Migrations/             # Database migrations
│       │   └── AppDbContext.cs         # DbContext
│       ├── Payments/
│       │   ├── Repositories/           # PaymentRepository
│       │   └── Services/               # PaymentGateway
│       └── DependencyInjection.cs      # Dependency configuration
│
├── tests/
│   └── Fiap.CloudGames.Tests/         # Unit Tests
│
├── .dockerignore
├── .editorconfig
├── .gitattributes
├── .gitignore
├── Dockerfile
├── cloud-games-fase-2-payments.sln
├── global.json
└── README.md
```

---

<a id="arquitetura-do-projeto"></a>
## Project Architecture 🏛️

This microservice follows a **layered architecture** (Clean Architecture / Onion Architecture), separating responsibilities and making maintenance and testing easier.

### Main Layers

- **Worker (Fiap.CloudGames.Worker)**: Background service that runs continuously consuming messages + REST API with a webhook endpoint
- **Application (Fiap.CloudGames.Application)**: Application services, use cases, command consumers, and event publishers
- **Domain (Fiap.CloudGames.Domain)**: Entities, value objects, enums, and interfaces (contracts)
- **Infrastructure (Fiap.CloudGames.Infrastructure)**: Concrete persistence (EF Core) and messaging (RabbitMQ/MassTransit) implementations

### Technologies Used

- **Framework**: .NET 8
- **Application Type**: Web API with Background Service (Worker + REST API)
- **Database**: SQL Server with Entity Framework Core
- **Messaging**: RabbitMQ with MassTransit
- **Logging**: Serilog with a Grafana Loki sink
- **API Documentation**: Swagger/OpenAPI
- **Containerization**: Docker (multi-stage build)
- **Orchestration**: Kubernetes

### Dependency Diagram

```mermaid
graph TD
    A[Fiap.CloudGames.Worker] --> B[Fiap.CloudGames.Application]
    A --> D[Fiap.CloudGames.Infrastructure]
    
    B --> C[Fiap.CloudGames.Domain]
    
    D --> C
    D --> E[SQL Server]
    D --> F[RabbitMQ]
    D --> G[Loki]
    
    F --> H[Payments Commands Queue]
    H --> B
    B --> I[Catalog Events Queue]
    B --> J[Notifications Events Queue]
```

### Main Libraries

- `Microsoft.EntityFrameworkCore.SqlServer` - SQL Server provider for EF Core
- `MassTransit.RabbitMQ` - Messaging with RabbitMQ
- `Serilog.AspNetCore` - Structured logging
- `Serilog.Sinks.Grafana.Loki` - Serilog sink for Loki
- `Microsoft.Extensions.Hosting` - Worker Services support

---

<a id="variaveis-de-ambiente"></a>
## Environment Variables 🔐

### Sensitive Settings (Secrets)

These variables must be configured through **User Secrets** (local development) or **Kubernetes Secrets** (production/cluster):

| Variable | Description | Example |
|----------|-----------|---------|
| `ConnectionStrings__DefaultConnection` | SQL Server connection string | `Server=sqlserver-service,1433;Database=CloudGamesPayments;User Id=sa;Password=***;TrustServerCertificate=True;` |
| `RabbitMq__HostName` | RabbitMQ hostname | `rabbitmq-service` |
| `RabbitMq__UserName` | RabbitMQ username | `guest` |
| `RabbitMq__Password` | RabbitMQ password | `***` |
| `PaymentSettings__WebhookApiKey` | API key for gateway callback webhook authentication | `your-256-bit-secret` |

### Non-Sensitive Settings (ConfigMaps)

These variables can be configured through **appsettings.json** (development) or **Kubernetes ConfigMaps** (cluster):

| Variable | Description | Default Value |
|----------|-----------|--------------|
| `ASPNETCORE_ENVIRONMENT` | Runtime environment | `Development` / `Production` |
| `Queues__Payments__Commands` | Payments command queue name | `payments.commands` |
| `Queues__Payments__Events` | Payments event queue name | `payments.events` |
| `Queues__Catalog__Events` | Catalog event queue name | `catalog.events` |
| `Queues__Notifications__Events` | Notification event queue name | `notifications.events` |
| `Loki__Url` | Loki server URL for logging | `http://loki-service:3100` |

---

## Related Repositories 🔗

- **[Orchestration](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration)**: Docker Compose and Kubernetes for all infrastructure
- **[Users](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-users)**: Authentication and authorization microservice
- **[Catalog](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-catalog)**: Game and order management microservice
- **[Notifications](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-notifications)**: Notification delivery microservice