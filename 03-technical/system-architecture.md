# LulaX System Architecture

## Detailed Component Architecture

### Microservices Breakdown

#### 1. User Service
**Responsibilities**:
- User registration and authentication
- Profile management
- Smart wallet creation and management
- Device connection management

**Technology**:
- Node.js/TypeScript
- Express.js
- PostgreSQL (user data)
- Redis (sessions)

**Endpoints**:
- `POST /api/v1/users/register`
- `POST /api/v1/users/login`
- `GET /api/v1/users/profile`
- `PUT /api/v1/users/profile`
- `POST /api/v1/users/wallet/create`

---

#### 2. Workout Service
**Responsibilities**:
- Workout data ingestion from wearables
- Data normalization and storage
- Workout history management
- Gym check-in processing

**Technology**:
- Node.js/TypeScript
- Express.js
- PostgreSQL (workout data)
- Message Queue (async processing)

**Endpoints**:
- `POST /api/v1/workouts/sync`
- `GET /api/v1/workouts/history`
- `POST /api/v1/workouts/check-in`
- `GET /api/v1/workouts/:id`

---

#### 3. Verification Service
**Responsibilities**:
- AI verification orchestration
- Verification scoring
- Flag management
- Review workflow

**Technology**:
- Node.js/TypeScript
- Express.js
- Python ML Service (gRPC)
- PostgreSQL (verification records)

**Endpoints**:
- `POST /api/v1/verification/verify`
- `GET /api/v1/verification/:id`
- `POST /api/v1/verification/review`
- `GET /api/v1/verification/flagged`

---

#### 4. Blockchain Service
**Responsibilities**:
- SBT minting
- Attestation management
- Transaction handling
- Gas sponsorship (paymaster)

**Technology**:
- Node.js/TypeScript
- ethers.js
- PostgreSQL (transaction records)
- Polygon RPC

**Endpoints**:
- `POST /api/v1/blockchain/mint-sbt`
- `GET /api/v1/blockchain/sbt/:id`
- `POST /api/v1/blockchain/attestation/create`
- `GET /api/v1/blockchain/attestation/:id`

---

#### 5. Gym Service
**Responsibilities**:
- Gym management
- QR code generation
- Member management
- Analytics and reporting

**Technology**:
- Node.js/TypeScript
- Express.js
- PostgreSQL (gym data)
- QR Code library

**Endpoints**:
- `POST /api/v1/gyms/register`
- `GET /api/v1/gyms/:id`
- `POST /api/v1/gyms/:id/qr-codes`
- `GET /api/v1/gyms/:id/members`
- `GET /api/v1/gyms/:id/analytics`

---

#### 6. Notification Service
**Responsibilities**:
- Email notifications
- Push notifications
- In-app notifications
- Notification preferences

**Technology**:
- Node.js/TypeScript
- Express.js
- SendGrid (email)
- Firebase Cloud Messaging (push)
- PostgreSQL (notification logs)

**Endpoints**:
- `POST /api/v1/notifications/send`
- `GET /api/v1/notifications/history`
- `PUT /api/v1/notifications/preferences`

---

#### 7. Agent Service
**Responsibilities**:
- Natural language understanding (NLU)
- Intent recognition and entity extraction
- Context management and session memory
- Action orchestration across services
- Response generation (natural language)
- Voice interface (speech-to-text, text-to-speech)

**Technology**:
- Node.js/TypeScript
- Express.js
- LLM APIs (OpenAI, Anthropic)
- MCP Framework (Model Context Protocol)
- Speech services (Google, AWS)
- PostgreSQL (conversation history, context)
- Redis (session cache)

**Endpoints**:
- `POST /api/v1/agent/chat` - Text-based agent interaction
- `POST /api/v1/agent/voice` - Voice-based agent interaction
- `GET /api/v1/agent/conversations` - Get conversation history
- `POST /api/v1/agent/context` - Update agent context
- `DELETE /api/v1/agent/context` - Clear agent context

---

## Database Architecture

### PostgreSQL Schema

#### Users Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20),
    password_hash VARCHAR(255) NOT NULL,
    wallet_address VARCHAR(42),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Workouts Table
```sql
CREATE TABLE workouts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    workout_type VARCHAR(50),
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    duration INTEGER, -- seconds
    heart_rate_data JSONB,
    motion_data JSONB,
    gym_check_in_id UUID REFERENCES gym_check_ins(id),
    verification_score DECIMAL(3,2),
    verification_status VARCHAR(20), -- pending, verified, rejected
    sbt_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

#### SBTs Table
```sql
CREATE TABLE sbts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    workout_id UUID REFERENCES workouts(id),
    token_id VARCHAR(255) UNIQUE,
    contract_address VARCHAR(42),
    metadata_cid VARCHAR(255),
    attestation_id UUID REFERENCES attestations(id),
    created_at TIMESTAMP DEFAULT NOW()
);
```

#### Gyms Table
```sql
CREATE TABLE gyms (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    address TEXT,
    latitude DECIMAL(10,8),
    longitude DECIMAL(11,8),
    qr_code_data TEXT,
    admin_user_id UUID REFERENCES users(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Conversation History Table
```sql
CREATE TABLE conversation_history (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    session_id VARCHAR(255) NOT NULL,
    message_type VARCHAR(20) NOT NULL, -- user, agent
    message_text TEXT NOT NULL,
    intent VARCHAR(100),
    entities JSONB,
    response_data JSONB,
    created_at TIMESTAMP DEFAULT NOW(),
    
    INDEX idx_conversation_user_id (user_id),
    INDEX idx_conversation_session_id (session_id),
    INDEX idx_conversation_created_at (created_at)
);
```

#### Agent Context Table
```sql
CREATE TABLE agent_context (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    session_id VARCHAR(255) NOT NULL,
    context_data JSONB NOT NULL,
    summary TEXT,
    expires_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    
    INDEX idx_context_user_id (user_id),
    INDEX idx_context_session_id (session_id)
);
```

### Indexing Strategy

**Primary Indexes**:
- `users.email` - Unique index for login
- `workouts.user_id` - Foreign key index
- `workouts.created_at` - For time-based queries
- `sbts.token_id` - Unique index for blockchain queries
- `gyms.admin_user_id` - Foreign key index

**Composite Indexes**:
- `(workouts.user_id, workouts.created_at)` - User workout history
- `(workouts.verification_status, workouts.created_at)` - Flagged verifications

---

## API Gateway Design

### Gateway Functions
- **Routing**: Route requests to appropriate services
- **Authentication**: Validate JWT tokens
- **Rate Limiting**: Prevent abuse
- **Request Validation**: Validate input data
- **Error Handling**: Standardized error responses
- **Logging**: Request/response logging

### Gateway Implementation
- **Technology**: AWS API Gateway or Kong
- **Authentication**: JWT validation middleware
- **Rate Limiting**: Redis-based rate limiting
- **Caching**: Response caching for read-heavy endpoints

---

## Message Queue Architecture

### Queue Design
- **Workout Processing Queue**: Async workout data processing
- **Verification Queue**: Verification requests
- **Notification Queue**: Email and push notifications
- **Blockchain Queue**: SBT minting transactions
- **Agent Queue**: Agent action orchestration, multi-step workflows

### Technology
- **RabbitMQ** or **AWS SQS**
- **Message Format**: JSON
- **Retry Logic**: Exponential backoff
- **Dead Letter Queue**: Failed messages

---

## Caching Strategy

### Cache Layers

#### 1. Application Cache (Redis)
- **User Sessions**: 24-hour TTL
- **Workout Data**: 1-hour TTL
- **SBT Metadata**: 6-hour TTL
- **Gym Data**: 12-hour TTL
- **Agent Context**: 1-hour TTL (session context)
- **Agent Responses**: 5-minute TTL (common queries)

#### 2. CDN Cache (CloudFront)
- **Static Assets**: Images, CSS, JS
- **API Responses**: Cacheable GET requests
- **TTL**: 1 hour to 24 hours

#### 3. Database Query Cache
- **Frequently Accessed Queries**: Cached in Redis
- **TTL**: 5 minutes to 1 hour

---

## CDN & Static Assets

### Static Assets
- **Mobile App**: React Native bundle
- **Web Dashboard**: Next.js static files
- **Images**: User avatars, gym logos, badges
- **Documents**: PDF reports, certificates

### CDN Configuration
- **Provider**: AWS CloudFront
- **Caching**: Aggressive caching for static assets
- **Compression**: Gzip/Brotli compression
- **HTTPS**: SSL/TLS for all assets

---

*This system architecture document will be updated as the system evolves.*

