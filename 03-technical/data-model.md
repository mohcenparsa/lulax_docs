# LulaX Data Model

## Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ WORKOUTS : has
    USERS ||--o{ SBTS : owns
    USERS ||--o{ DEVICE_CONNECTIONS : has
    USERS ||--o{ GYMS : administers
    
    WORKOUTS ||--o| VERIFICATIONS : has
    WORKOUTS ||--o| GYM_CHECK_INS : has
    WORKOUTS ||--o| SBTS : generates
    
    VERIFICATIONS ||--o| ATTESTATIONS : creates
    VERIFICATIONS ||--o| FLAGGED_EVENTS : may_create
    
    GYMS ||--o{ GYM_CHECK_INS : has
    GYMS ||--o{ GYM_MEMBERS : has
    GYMS ||--o{ QR_CODES : generates
    
    SBTS ||--|| ATTESTATIONS : linked_to
    
    USERS {
        uuid id PK
        string email UK
        string phone
        string password_hash
        string wallet_address
        timestamp created_at
        timestamp updated_at
    }
    
    WORKOUTS {
        uuid id PK
        uuid user_id FK
        string workout_type
        timestamp start_time
        timestamp end_time
        integer duration
        jsonb heart_rate_data
        jsonb motion_data
        uuid gym_check_in_id FK
        decimal verification_score
        string verification_status
        string sbt_id
        timestamp created_at
        timestamp updated_at
    }
    
    SBTS {
        uuid id PK
        uuid user_id FK
        uuid workout_id FK
        string token_id UK
        string contract_address
        string metadata_cid
        uuid attestation_id FK
        timestamp created_at
    }
    
    VERIFICATIONS {
        uuid id PK
        uuid workout_id FK
        decimal score
        string status
        jsonb features
        jsonb anomaly_reasons
        timestamp created_at
    }
    
    GYMS {
        uuid id PK
        string name
        text address
        decimal latitude
        decimal longitude
        uuid admin_user_id FK
        timestamp created_at
        timestamp updated_at
    }
```

---

## Database Schema

### Core Tables

#### users
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20),
    password_hash VARCHAR(255) NOT NULL,
    wallet_address VARCHAR(42),
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    date_of_birth DATE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    
    INDEX idx_users_email (email),
    INDEX idx_users_wallet_address (wallet_address)
);
```

#### workouts
```sql
CREATE TABLE workouts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    workout_type VARCHAR(50) NOT NULL,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    duration INTEGER NOT NULL, -- seconds
    heart_rate_data JSONB,
    motion_data JSONB,
    gym_check_in_id UUID REFERENCES gym_check_ins(id),
    verification_score DECIMAL(3,2),
    verification_status VARCHAR(20) DEFAULT 'pending', -- pending, verified, rejected
    sbt_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    
    INDEX idx_workouts_user_id (user_id),
    INDEX idx_workouts_created_at (created_at),
    INDEX idx_workouts_status (verification_status),
    INDEX idx_workouts_user_created (user_id, created_at)
);
```

#### sbts
```sql
CREATE TABLE sbts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    workout_id UUID REFERENCES workouts(id),
    token_id VARCHAR(255) UNIQUE NOT NULL,
    contract_address VARCHAR(42) NOT NULL,
    metadata_cid VARCHAR(255),
    attestation_id UUID REFERENCES attestations(id),
    created_at TIMESTAMP DEFAULT NOW(),
    
    INDEX idx_sbts_user_id (user_id),
    INDEX idx_sbts_token_id (token_id),
    INDEX idx_sbts_contract (contract_address, token_id)
);
```

#### verifications
```sql
CREATE TABLE verifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workout_id UUID NOT NULL REFERENCES workouts(id) ON DELETE CASCADE,
    score DECIMAL(3,2) NOT NULL,
    status VARCHAR(20) NOT NULL, -- passed, failed, flagged
    features JSONB,
    anomaly_reasons JSONB,
    model_version VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW(),
    
    INDEX idx_verifications_workout_id (workout_id),
    INDEX idx_verifications_status (status),
    INDEX idx_verifications_score (score)
);
```

#### gyms
```sql
CREATE TABLE gyms (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    address TEXT,
    city VARCHAR(100),
    state VARCHAR(100),
    country VARCHAR(100),
    postal_code VARCHAR(20),
    latitude DECIMAL(10,8),
    longitude DECIMAL(11,8),
    admin_user_id UUID NOT NULL REFERENCES users(id),
    subscription_tier VARCHAR(50) DEFAULT 'basic',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    
    INDEX idx_gyms_admin_user_id (admin_user_id),
    INDEX idx_gyms_location (latitude, longitude)
);
```

#### gym_check_ins
```sql
CREATE TABLE gym_check_ins (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    gym_id UUID NOT NULL REFERENCES gyms(id) ON DELETE CASCADE,
    workout_id UUID REFERENCES workouts(id),
    check_in_time TIMESTAMP NOT NULL,
    qr_code_data TEXT,
    location_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW(),
    
    INDEX idx_check_ins_user_id (user_id),
    INDEX idx_check_ins_gym_id (gym_id),
    INDEX idx_check_ins_time (check_in_time)
);
```

#### attestations
```sql
CREATE TABLE attestations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sbt_id UUID REFERENCES sbts(id),
    issuer_address VARCHAR(42) NOT NULL,
    recipient_address VARCHAR(42) NOT NULL,
    badge_id VARCHAR(255) NOT NULL,
    timestamp TIMESTAMP NOT NULL,
    cid VARCHAR(255) NOT NULL,
    score DECIMAL(3,2),
    on_chain_tx_hash VARCHAR(66),
    created_at TIMESTAMP DEFAULT NOW(),
    
    INDEX idx_attestations_recipient (recipient_address),
    INDEX idx_attestations_issuer (issuer_address),
    INDEX idx_attestations_tx_hash (on_chain_tx_hash)
);
```

---

## Data Structures

### Workout Data Schema

```typescript
interface Workout {
  id: string;
  user_id: string;
  workout_type: 'running' | 'cycling' | 'strength' | 'cardio' | 'other';
  start_time: Date;
  end_time: Date;
  duration: number; // seconds
  heart_rate_data: HeartRateData[];
  motion_data: MotionData[];
  gym_check_in_id?: string;
  verification_score?: number;
  verification_status: 'pending' | 'verified' | 'rejected';
  sbt_id?: string;
  created_at: Date;
  updated_at: Date;
}

interface HeartRateData {
  timestamp: Date;
  bpm: number;
  zone?: number; // 1-5
}

interface MotionData {
  timestamp: Date;
  steps?: number;
  cadence?: number; // steps per minute
  distance?: number; // meters
  speed?: number; // m/s
}
```

### SBT Metadata Schema

```typescript
interface SBTMetadata {
  name: string;
  description: string;
  image: string; // IPFS CID
  attributes: Attribute[];
  proof_cid: string; // IPFS CID for proof bundle
  external_url?: string;
}

interface Attribute {
  trait_type: string;
  value: string | number;
}

// Example
const exampleMetadata: SBTMetadata = {
  name: "Verified 30-Minute Workout",
  description: "30-minute verified workout at Gold's Gym",
  image: "ipfs://Qm...",
  attributes: [
    { trait_type: "Duration", value: "30 minutes" },
    { trait_type: "Verification Score", value: "0.92" },
    { trait_type: "Gym", value: "Gold's Gym" },
    { trait_type: "Date", value: "2025-01-15" }
  ],
  proof_cid: "ipfs://Qm..."
};
```

### Verification Data Schema

```typescript
interface Verification {
  id: string;
  workout_id: string;
  score: number; // 0-1
  status: 'passed' | 'failed' | 'flagged';
  features: VerificationFeatures;
  anomaly_reasons?: string[];
  model_version: string;
  created_at: Date;
}

interface VerificationFeatures {
  heart_rate_zone_match: boolean;
  motion_data_present: boolean;
  gym_check_in: boolean;
  duration_met: boolean;
  hr_variability: number;
  step_frequency: number;
  gps_match?: boolean;
}
```

---

## Data Relationships

### One-to-Many
- **User → Workouts**: One user has many workouts
- **User → SBTs**: One user has many SBTs
- **Gym → Check-ins**: One gym has many check-ins
- **Workout → Verification**: One workout has one verification

### Many-to-One
- **Workout → User**: Many workouts belong to one user
- **Check-in → Gym**: Many check-ins belong to one gym
- **SBT → User**: Many SBTs belong to one user

### One-to-One
- **Workout → Verification**: One workout has one verification
- **SBT → Attestation**: One SBT has one attestation

---

## Indexing Strategy

### Primary Indexes
- All primary keys (id columns)
- Unique constraints (email, token_id)

### Foreign Key Indexes
- `workouts.user_id`
- `workouts.gym_check_in_id`
- `sbts.user_id`
- `sbts.workout_id`
- `gym_check_ins.user_id`
- `gym_check_ins.gym_id`

### Query Optimization Indexes
- `workouts(user_id, created_at)` - User workout history
- `workouts(verification_status, created_at)` - Flagged verifications
- `sbts(contract_address, token_id)` - Blockchain queries
- `gyms(latitude, longitude)` - Location queries

### Composite Indexes
- `(workouts.user_id, workouts.created_at DESC)` - Recent workouts
- `(verifications.status, verifications.score)` - Verification analytics

---

## Data Migration Plans

### Initial Migration
1. Create all tables with indexes
2. Set up foreign key constraints
3. Create initial admin user
4. Seed test data (optional)

### Future Migrations
- **Version Control**: Use migration tools (Knex, TypeORM)
- **Backward Compatibility**: Maintain backward compatibility
- **Rollback Plan**: Ability to rollback migrations
- **Data Validation**: Validate data before migration

### Migration Scripts
```sql
-- Example migration
BEGIN;

CREATE TABLE IF NOT EXISTS users (
    -- table definition
);

CREATE INDEX IF NOT EXISTS idx_users_email ON users(email);

COMMIT;
```

---

## Data Retention Policies

### User Data
- **Active Users**: Retain indefinitely
- **Inactive Users**: Retain for 2 years, then anonymize
- **Deleted Users**: Soft delete, retain for 90 days

### Workout Data
- **Verified Workouts**: Retain indefinitely (linked to SBTs)
- **Unverified Workouts**: Retain for 1 year
- **Raw Data**: Retain for 90 days, then aggregate

### Verification Data
- **Verification Records**: Retain for 2 years
- **Anomaly Data**: Retain for 1 year for model training

### Compliance
- **GDPR**: Right to deletion, data portability
- **UAE**: Data retention per local regulations
- **Audit Logs**: Retain for 7 years

---

*This data model will be updated as the system evolves and requirements change.*

