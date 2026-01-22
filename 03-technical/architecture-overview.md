# LulaX Architecture Overview

## High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[Mobile App<br/>React Native]
        B[Web Dashboard<br/>Next.js]
        C[Gym Admin Portal<br/>Next.js]
    end

    subgraph "API Gateway"
        D[API Gateway<br/>Authentication, Routing]
    end

    subgraph "Application Services"
        E[User Service]
        F[Workout Service]
        G[Verification Service]
        H[Blockchain Service]
        I[Gym Service]
        J[Notification Service]
        AS[Agent Service]
    end

    subgraph "AI/ML Services"
        K[AI Verification<br/>PyTorch]
        L[Anomaly Detection<br/>PyTorch]
    end

    subgraph "Data Layer"
        M[(PostgreSQL<br/>Primary DB)]
        N[(Redis<br/>Cache)]
        O[(AWS S3<br/>File Storage)]
        P[IPFS<br/>Proof Storage]
    end

    subgraph "Blockchain"
        Q[Polygon PoS<br/>Smart Contracts]
        R[The Graph<br/>Indexing]
    end

    subgraph "External Services"
        S[Apple HealthKit]
        T[Google Fit]
        U[Fitbit API]
    end

    A --> D
    B --> D
    C --> D
    D --> E
    D --> F
    D --> G
    D --> H
    D --> I
    D --> J
    D --> AS
    F --> K
    F --> L
    G --> K
    G --> L
    E --> M
    F --> M
    G --> M
    H --> M
    I --> M
    E --> N
    F --> N
    H --> Q
    Q --> R
    F --> S
    F --> T
    F --> U
    H --> P
    K --> O
    L --> O
    AS --> E
    AS --> F
    AS --> G
    AS --> H
    AS --> I
    AS --> M
```

---

## System Boundaries

### Core System
- User management and authentication
- Workout data ingestion and storage
- AI-powered verification
- Blockchain credential minting
- Gym management and admin tools

### External Systems
- Wearable device APIs (Apple, Google, Fitbit)
- Blockchain networks (Polygon)
- IPFS storage
- Third-party services (email, push notifications)

### Integration Points
- **Wearable APIs**: OAuth 2.0, REST APIs
- **Blockchain**: Web3 RPC, smart contract calls
- **IPFS**: HTTP API for file storage
- **Third-Party**: REST APIs, webhooks

---

## Component Interactions

### User Registration Flow

```mermaid
sequenceDiagram
    participant U as User
    participant App as Mobile App
    participant API as API Gateway
    participant US as User Service
    participant BS as Blockchain Service
    participant BC as Blockchain

    U->>App: Sign up
    App->>API: POST /api/v1/auth/register
    API->>US: Create user
    US->>US: Generate credentials
    US->>BS: Create smart wallet
    BS->>BC: Deploy wallet contract
    BC->>BS: Wallet address
    BS->>US: Wallet created
    US->>API: User created
    API->>App: Success response
    App->>U: Registration complete
```

### Workout Verification Flow

```mermaid
sequenceDiagram
    participant W as Wearable
    participant WS as Workout Service
    participant VS as Verification Service
    participant AI as AI Model
    participant BS as Blockchain Service
    participant BC as Blockchain

    W->>WS: Sync workout data
    WS->>WS: Normalize data
    WS->>VS: Request verification
    VS->>AI: Submit for verification
    AI->>AI: Extract features, verify
    AI->>VS: Verification score (0.92)
    alt Score >= 0.85
        VS->>BS: Request SBT mint
        BS->>BC: Mint SBT (gasless)
        BC->>BS: SBT issued
        BS->>VS: SBT minted
        VS->>WS: Verification complete
    else Score < 0.85
        VS->>WS: Flagged for review
    end
```

### Agent-Triggered Verification Flow

```mermaid
sequenceDiagram
    participant U as User
    participant Agent as Agent Service
    participant WS as Workout Service
    participant VS as Verification Service
    participant AI as AI Model
    participant BS as Blockchain Service
    participant BC as Blockchain

    U->>Agent: "Verify my workout from this morning"
    Agent->>Agent: Understand intent, extract entities
    Agent->>WS: Query workout data
    WS->>Agent: Return workout data
    Agent->>VS: Trigger verification
    VS->>AI: Submit for verification
    AI->>VS: Verification score (0.92)
    VS->>BS: Request SBT mint
    BS->>BC: Mint SBT (gasless)
    BC->>BS: SBT issued
    BS->>Agent: SBT minted
    Agent->>U: "Your workout is verified! Score: 0.92. SBT minted."
```

---

## Technology Choices Rationale

### Frontend: React Native + Next.js
- **React Native**: Cross-platform mobile development, code reuse
- **Next.js**: Server-side rendering, SEO, performance
- **TypeScript**: Type safety, better developer experience

### Backend: Node.js/TypeScript
- **Node.js**: JavaScript ecosystem, fast development
- **TypeScript**: Type safety, better maintainability
- **Express**: Lightweight, flexible framework

### Database: PostgreSQL
- **PostgreSQL**: ACID compliance, relational data, JSON support
- **Redis**: Fast caching, session storage

### Blockchain: Polygon
- **Polygon PoS**: Low gas costs, fast transactions, EVM compatible
- **Future**: Polygon zkEVM for enhanced privacy and scaling

### AI/ML: PyTorch
- **PyTorch**: Flexible, research-friendly, good ecosystem
- **Mediapipe**: Open-source pose detection

### Agent Interface: LLM + MCP
- **LLM APIs**: OpenAI, Anthropic for natural language understanding
- **MCP Framework**: Model Context Protocol for multi-service orchestration
- **Speech Services**: Google, AWS for voice interface
- **Rationale**: Enables natural language interactions, reduces user friction, competitive advantage

### Infrastructure: AWS
- **AWS**: Comprehensive services, global presence, reliability
- **Docker**: Containerization for consistency
- **Kubernetes**: Orchestration (future scaling)

---

## Deployment Architecture

### Production Environment

```
Internet
  ↓
AWS CloudFront (CDN)
  ↓
AWS Application Load Balancer
  ↓
┌─────────────────────────────────────┐
│  ECS/EKS Cluster                    │
│  ┌──────────┐  ┌──────────┐        │
│  │ API      │  │ Workout   │        │
│  │ Service  │  │ Service   │        │
│  └──────────┘  └──────────┘        │
│  ┌──────────┐  ┌──────────┐        │
│  │ Verify   │  │ Blockchain│        │
│  │ Service  │  │ Service  │        │
│  └──────────┘  └──────────┘        │
│  ┌──────────┐                       │
│  │ Agent    │                       │
│  │ Service  │                       │
│  └──────────┘                       │
└─────────────────────────────────────┘
  ↓
┌─────────────────────────────────────┐
│  Data Layer                         │
│  ┌──────────┐  ┌──────────┐        │
│  │ PostgreSQL│  │ Redis    │        │
│  │ (RDS)     │  │ (ElastiCache)     │
│  └──────────┘  └──────────┘        │
│  ┌──────────┐                       │
│  │ S3       │                       │
│  │ (Storage)│                       │
│  └──────────┘                       │
└─────────────────────────────────────┘
```

### AI/ML Deployment

```
Workout Data
  ↓
AWS SageMaker / GPU Instances
  ↓
┌─────────────────────────────────────┐
│  ML Inference Service               │
│  ┌──────────┐  ┌──────────┐        │
│  │ Verification│ │ Anomaly  │        │
│  │ Model      │ │ Detection│        │
│  └──────────┘  └──────────┘        │
└─────────────────────────────────────┘
  ↓
Results → Verification Service
```

---

## Security Architecture

### Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant App as App
    participant API as API Gateway
    participant Auth as Auth Service
    participant DB as Database

    U->>App: Login (email/password)
    App->>API: POST /api/v1/auth/login
    API->>Auth: Validate credentials
    Auth->>DB: Query user
    DB->>Auth: User data
    Auth->>Auth: Generate JWT
    Auth->>API: JWT token
    API->>App: Token + user data
    App->>App: Store token
    App->>U: Login successful
```

### Data Encryption

- **At Rest**: AES-256 encryption for sensitive data
- **In Transit**: TLS 1.3 for all communications
- **Keys**: AWS KMS for key management
- **Secrets**: AWS Secrets Manager

---

## Scalability Strategy

### Horizontal Scaling
- **Stateless Services**: All services designed to be stateless
- **Load Balancing**: Multiple instances behind load balancer
- **Auto-Scaling**: Auto-scale based on CPU, memory, request rate

### Database Scaling
- **Read Replicas**: Multiple read replicas for read-heavy workloads
- **Connection Pooling**: PgBouncer for connection management
- **Caching**: Redis for frequently accessed data

### Blockchain Scaling
- **L2 Solution**: Polygon for low gas costs and fast transactions
- **Batch Processing**: Batch multiple operations (future)
- **Indexing**: The Graph for fast on-chain queries

---

## Monitoring & Observability

### Metrics Collection
- **Application Metrics**: Prometheus, custom metrics
- **Infrastructure Metrics**: CloudWatch, Datadog
- **Business Metrics**: Custom tracking, analytics

### Logging
- **Centralized Logging**: ELK Stack or CloudWatch Logs
- **Structured Logging**: JSON format
- **Log Aggregation**: All services log to central location

### Tracing
- **Distributed Tracing**: OpenTelemetry, Jaeger
- **Request Tracing**: Track requests across services
- **Performance Monitoring**: Identify bottlenecks

---

*This architecture overview will be updated as the system evolves.*

