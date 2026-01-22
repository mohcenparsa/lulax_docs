# LulaX Technical Specification

## System Overview

LulaX is a Web3 + WebAI native platform that verifies fitness data and issues blockchain credentials. The system consists of:

- **Frontend**: React Native mobile app, Next.js web dashboard
- **Backend**: Node.js/TypeScript API services, Python ML services
- **Blockchain**: Polygon smart contracts (SBTs, AttestationRegistry)
- **AI/ML**: PyTorch models for verification and anomaly detection
- **Agent Interface**: LLM-powered agent service (Model Context Protocol)
- **Infrastructure**: AWS cloud, IPFS storage, The Graph indexing

---

## Technology Stack

### Frontend
- **Mobile**: React Native (iOS & Android)
- **Web**: Next.js 14 (React, TypeScript)
- **State Management**: Zustand, React Query
- **UI Components**: Tailwind CSS, shadcn/ui
- **Blockchain**: ethers.js, wagmi, viem

### Backend
- **API**: Node.js, Express, TypeScript
- **Database**: PostgreSQL (primary), Redis (cache)
- **Message Queue**: RabbitMQ or AWS SQS
- **File Storage**: AWS S3, IPFS (Pinata/Infura)
- **Authentication**: JWT, OAuth 2.0

### Blockchain
- **Network**: Polygon PoS (MVP) → Polygon zkEVM (future)
- **Smart Contracts**: Solidity, OpenZeppelin
- **Development**: Hardhat, Foundry
- **Indexing**: The Graph or custom indexer
- **Account Abstraction**: ERC-4337 (Paymaster)

### AI/ML
- **Framework**: PyTorch
- **Pose Detection**: Mediapipe, BlazePose
- **Deployment**: AWS SageMaker or custom GPU instances
- **Data Pipeline**: Apache Airflow or Prefect
- **Model Registry**: MLflow

### Agent Interface
- **LLM APIs**: OpenAI GPT-4, Anthropic Claude, or custom fine-tuned models
- **MCP Framework**: Model Context Protocol implementation
- **Speech-to-Text**: Google Speech-to-Text, AWS Transcribe
- **Text-to-Speech**: Google Text-to-Speech, AWS Polly
- **Agent Runtime**: Custom agent execution engine

### Infrastructure
- **Cloud**: AWS (EC2, RDS, S3, Lambda)
- **Containerization**: Docker, Kubernetes
- **CI/CD**: GitHub Actions
- **Monitoring**: Datadog, Sentry
- **Logging**: CloudWatch, ELK Stack

---

## Architecture Patterns

### Microservices Architecture
- **API Gateway**: Single entry point for all requests
- **Service Mesh**: Independent services with clear boundaries
- **Event-Driven**: Async communication via message queues
- **API-First**: RESTful APIs, GraphQL (future)

### Service Breakdown

#### 1. User Service
- User management, authentication, profiles
- Smart wallet management
- Device connections

#### 2. Workout Service
- Workout data ingestion
- Data normalization
- Workout history

#### 3. Verification Service
- AI verification logic
- Anomaly detection
- Verification scoring

#### 4. Blockchain Service
- SBT minting
- Attestation management
- Transaction handling

#### 5. Gym Service
- Gym management
- QR code generation
- Member management

#### 6. Notification Service
- Email notifications
- Push notifications
- In-app notifications

#### 7. Agent Service
- Natural language understanding (NLU)
- Intent recognition and entity extraction
- Context management and session memory
- Action orchestration across services
- Response generation (natural language)
- Voice interface (speech-to-text, text-to-speech)

---

## Component Specifications

### API Gateway

**Purpose**: Single entry point, routing, authentication

**Components**:
- **API Router**: Routes requests to services
- **Authentication Middleware**: JWT validation
- **Rate Limiting**: Per-user, per-IP limits
- **Request Validation**: Input validation, sanitization
- **Error Handling**: Standardized error responses

**Endpoints**:
- `/api/v1/auth/*` - Authentication
- `/api/v1/users/*` - User management
- `/api/v1/workouts/*` - Workout data
- `/api/v1/verification/*` - Verification
- `/api/v1/blockchain/*` - Blockchain operations
- `/api/v1/gyms/*` - Gym management
- `/api/v1/agent/*` - Agent interface (chat, voice, queries)

---

### Data Flow Diagrams

#### Workout Verification Flow

```mermaid
flowchart TD
    A[Wearable Device] -->|Sync Data| B[Workout Service]
    C[Gym QR Check-In] -->|Check-In Data| B
    B -->|Normalize Data| D[Verification Service]
    D -->|Extract Features| E[AI Model]
    E -->|Verification Score| D
    D -->|Score >= 0.85| F[Blockchain Service]
    D -->|Score < 0.85| G[Flag for Review]
    F -->|Mint SBT| H[Polygon Blockchain]
    H -->|SBT Issued| I[User Dashboard]
    G -->|Manual Review| J[Gym Admin]
    J -->|Approve| F
```

#### SBT Minting Flow

```mermaid
sequenceDiagram
    participant VS as Verification Service
    participant BS as Blockchain Service
    participant IPFS as IPFS Storage
    participant BC as Polygon Blockchain
    participant PM as Paymaster

    VS->>BS: Verification passed, request SBT
    BS->>BS: Generate proof bundle
    BS->>IPFS: Upload proof bundle
    IPFS->>BS: Return CID
    BS->>BS: Prepare SBT metadata
    BS->>PM: Request gas sponsorship
    PM->>BC: Submit transaction (gasless)
    BC->>BS: Transaction confirmed
    BS->>VS: SBT minted
```

---

## Integration Points

### Wearable APIs
- **Apple HealthKit**: iOS HealthKit Framework
- **Google Fit**: Google Fit REST API
- **Fitbit**: Fitbit Web API

### Blockchain
- **Polygon RPC**: Alchemy, Infura, or QuickNode
- **IPFS**: Pinata or Infura IPFS
- **The Graph**: Subgraph for indexing

### Third-Party Services
- **Email**: SendGrid or AWS SES
- **Push Notifications**: Firebase Cloud Messaging
- **Analytics**: Mixpanel, Amplitude
- **Error Tracking**: Sentry
- **LLM APIs**: OpenAI, Anthropic (for agent interface)
- **Speech Services**: Google Speech API, AWS Transcribe/Polly

---

## Performance Requirements

### API Performance
- **Response Time**: <200ms for 95% of requests
- **Throughput**: 1,000 requests/second
- **Availability**: 99.9% uptime

### Blockchain Performance
- **SBT Minting**: <30 seconds from verification to on-chain
- **Gas Costs**: <$0.10 per SBT mint
- **Transaction Finality**: <30 seconds (Polygon)

### AI/ML Performance
- **Verification Time**: <5 seconds per workout
- **Model Inference**: <2 seconds
- **Batch Processing**: 100 workouts/minute

### Agent Performance
- **Response Time**: <3 seconds for 95% of agent requests
- **Intent Accuracy**: >80% intent recognition accuracy
- **Task Success Rate**: >90% successful task completion
- **Voice Latency**: <2 seconds speech-to-text, <1 second text-to-speech

---

## Scalability Considerations

### Horizontal Scaling
- **Stateless Services**: All services stateless for easy scaling
- **Load Balancing**: AWS ALB/NLB for traffic distribution
- **Auto-Scaling**: Auto-scaling groups based on metrics

### Database Scaling
- **Read Replicas**: PostgreSQL read replicas for read-heavy workloads
- **Sharding**: Future sharding strategy for large datasets
- **Caching**: Redis for frequently accessed data

### Blockchain Scaling
- **L2 Solution**: Polygon for low gas costs
- **Batch Minting**: Batch multiple SBTs in single transaction (future)
- **Indexing**: The Graph for fast queries

---

## Security Considerations

### Authentication & Authorization
- **JWT Tokens**: Secure token-based authentication
- **OAuth 2.0**: For wearable integrations
- **Role-Based Access Control**: Admin, gym, user roles
- **API Keys**: For service-to-service communication

### Data Security
- **Encryption at Rest**: AES-256 encryption for sensitive data
- **Encryption in Transit**: TLS 1.3 for all communications
- **Key Management**: AWS KMS or HashiCorp Vault
- **Secrets Management**: AWS Secrets Manager

### Smart Contract Security
- **Audits**: Multiple security audits (Trail of Bits, OpenZeppelin)
- **Access Control**: Role-based access in contracts
- **Upgradeability**: UUPS proxy pattern with timelock
- **Bug Bounty**: Public bug bounty program

---

## Monitoring & Observability

### Metrics
- **Application Metrics**: Request rate, error rate, latency
- **Business Metrics**: SBTs minted, verifications, user growth
- **Infrastructure Metrics**: CPU, memory, disk, network

### Logging
- **Structured Logging**: JSON format, centralized logging
- **Log Levels**: DEBUG, INFO, WARN, ERROR
- **Retention**: 30 days for application logs, 90 days for audit logs

### Alerting
- **Critical Alerts**: PagerDuty for on-call
- **Warning Alerts**: Slack notifications
- **Alert Rules**: Based on error rates, latency, availability

---

## Deployment Architecture

### Environments
- **Development**: Local development, Docker Compose
- **Staging**: AWS staging environment, testnet blockchain
- **Production**: AWS production, mainnet blockchain

### CI/CD Pipeline
1. **Code Commit**: GitHub repository
2. **Build**: Docker image build
3. **Test**: Unit tests, integration tests
4. **Deploy**: Staging deployment
5. **E2E Tests**: End-to-end tests
6. **Production**: Manual approval, production deployment

### Infrastructure as Code
- **Terraform**: Infrastructure provisioning
- **Kubernetes**: Container orchestration (future)
- **Helm Charts**: Kubernetes deployments

---

*This technical specification will be updated as the system evolves.*

