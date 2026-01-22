# LulaX Feature Specifications

## Overview

This document provides detailed specifications for all LulaX features, including MVP features and future enhancements.

---

## MVP Features

### 1. Wearable Integration

#### 1.1 Apple HealthKit Integration

**Description**: Connect and sync data from Apple HealthKit.

**Requirements**:
- OAuth 2.0 authentication flow
- Request specific data scopes (heart rate, steps, workouts, active energy)
- Real-time data sync (background sync)
- Data normalization to standard schema
- Consent management UI

**Technical Specs**:
- **API**: HealthKit Framework (iOS)
- **Data Scopes**: 
  - `HKQuantityTypeIdentifierHeartRate`
  - `HKQuantityTypeIdentifierStepCount`
  - `HKWorkoutType`
  - `HKQuantityTypeIdentifierActiveEnergyBurned`
- **Sync Frequency**: Real-time (background sync)
- **Error Handling**: Retry logic, offline queue

**User Flow**:
1. User taps "Connect Apple Health"
2. OAuth flow initiated
3. User selects data scopes
4. Authorization granted
5. Data sync begins
6. Success confirmation

**Acceptance Criteria**:
- ✅ OAuth flow completes successfully
- ✅ Data syncs within 5 minutes of workout
- ✅ All requested data scopes accessible
- ✅ Error handling for denied permissions
- ✅ Data normalized correctly

---

#### 1.2 Google Fit Integration

**Description**: Connect and sync data from Google Fit.

**Requirements**:
- OAuth 2.0 authentication flow
- Request specific data scopes
- Real-time data sync
- Data normalization
- Consent management

**Technical Specs**:
- **API**: Google Fit REST API
- **Data Scopes**:
  - `https://www.googleapis.com/auth/fitness.activity.read`
  - `https://www.googleapis.com/auth/fitness.heart_rate.read`
  - `https://www.googleapis.com/auth/fitness.location.read`
- **Sync Frequency**: Real-time (webhook or polling)
- **Error Handling**: Retry logic, rate limiting

**User Flow**: Similar to Apple HealthKit

**Acceptance Criteria**: Similar to Apple HealthKit

---

#### 1.3 Fitbit Integration

**Description**: Connect and sync data from Fitbit.

**Requirements**:
- OAuth 2.0 authentication flow
- Request specific data scopes
- Data sync (API rate limits)
- Data normalization
- Consent management

**Technical Specs**:
- **API**: Fitbit Web API
- **Data Scopes**:
  - `activity`
  - `heartrate`
  - `location`
- **Sync Frequency**: Every 15 minutes (rate limit)
- **Error Handling**: Rate limit handling, retry logic

**User Flow**: Similar to Apple HealthKit

**Acceptance Criteria**: Similar to Apple HealthKit

---

### 2. Gym Check-In System

#### 2.1 QR Code Generation

**Description**: Generate unique QR codes for gym locations.

**Requirements**:
- Unique QR code per gym location
- QR code contains gym ID and location data
- QR code expiration (optional)
- QR code regeneration
- Printable format

**Technical Specs**:
- **Format**: QR Code (ISO/IEC 18004)
- **Data Structure**: JSON with gym ID, location, timestamp
- **Size**: 256x256 pixels minimum
- **Error Correction**: Level M (15%)

**Admin Flow**:
1. Gym admin logs into portal
2. Navigates to QR code management
3. Generates QR code for location
4. Downloads/prints QR code
5. Displays QR code at gym entrance

**Acceptance Criteria**:
- ✅ QR code generated successfully
- ✅ QR code is scannable
- ✅ QR code contains correct data
- ✅ QR code can be regenerated
- ✅ Printable format available

---

#### 2.2 QR Code Scanning

**Description**: Scan QR code to check in at gym.

**Requirements**:
- Camera access for QR scanning
- QR code validation
- Location verification (optional)
- Check-in confirmation
- Check-in history

**Technical Specs**:
- **Library**: React Native QR Scanner
- **Validation**: Verify gym ID, check expiration
- **Location**: GPS verification (optional, within 100m)
- **Storage**: Check-in record in database

**User Flow**:
1. User opens app at gym
2. Taps "Check In"
3. Camera opens for QR scan
4. QR code scanned
5. Validation (gym ID, location)
6. Check-in confirmed
7. Success notification

**Acceptance Criteria**:
- ✅ QR code scans successfully
- ✅ Validation works correctly
- ✅ Location verification (if enabled)
- ✅ Check-in recorded
- ✅ User notified of success

---

### 3. AI Verification System

#### 3.1 Basic Verification (Rule-Based)

**Description**: Rule-based verification using HR, motion, and QR check-in.

**Requirements**:
- Heart rate zone validation
- Motion data validation (steps, cadence)
- QR check-in verification
- Duration validation
- Verification score calculation (0-1)

**Technical Specs**:
- **Input**: HR data, motion data, QR check-in, duration
- **Rules**:
  - HR in zone 3+ (moderate-vigorous): 0.3 points
  - Motion data present: 0.3 points
  - QR check-in: 0.3 points
  - Duration >= 20 minutes: 0.1 points
- **Output**: Verification score (0-1)
- **Threshold**: Score >= 0.85 for auto-verification

**Processing Flow**:
1. Receive workout data
2. Extract features (HR, motion, QR, duration)
3. Apply rules
4. Calculate score
5. Return score and decision

**Acceptance Criteria**:
- ✅ All rules applied correctly
- ✅ Score calculated accurately
- ✅ Threshold logic works
- ✅ Processing time <5 seconds
- ✅ Error handling for missing data

---

#### 3.2 Anomaly Detection

**Description**: Detect anomalies in workout data.

**Requirements**:
- Statistical anomaly detection
- Feature extraction
- Anomaly scoring
- Flagging suspicious activities
- Explainability (top 3 reasons)

**Technical Specs**:
- **Algorithm**: Isolation Forest or Local Outlier Factor
- **Features**: HR variability, step frequency, GPS patterns, time patterns
- **Output**: Anomaly score (0-1), top 3 reasons
- **Threshold**: Score < 0.7 flags for review

**Processing Flow**:
1. Extract features from workout data
2. Run anomaly detection model
3. Calculate anomaly score
4. Identify top 3 anomaly reasons
5. Return score and reasons

**Acceptance Criteria**:
- ✅ Anomalies detected accurately
- ✅ False positive rate <10%
- ✅ Processing time <5 seconds
- ✅ Explainability provided
- ✅ Top 3 reasons identified

---

### 4. Blockchain Credentials (SBTs)

#### 4.1 SBT Minting

**Description**: Mint Soulbound Tokens for verified workouts.

**Requirements**:
- Connect to Polygon blockchain
- Gasless transaction (account abstraction)
- SBT metadata (workout details, verification score)
- IPFS CID for proof bundle
- Transaction confirmation

**Technical Specs**:
- **Network**: Polygon PoS (MVP) → Polygon zkEVM (future)
- **Standard**: ERC-721 (SBT variant, non-transferable)
- **Gas Sponsorship**: Paymaster contract (ERC-4337)
- **Metadata**: JSON stored on IPFS
- **Transaction Time**: <30 seconds

**Minting Flow**:
1. Verification passed (score >= 0.85)
2. Generate proof bundle
3. Upload to IPFS
4. Get IPFS CID
5. Prepare SBT metadata
6. Call smart contract (gasless)
7. Wait for confirmation
8. Update database

**Acceptance Criteria**:
- ✅ SBT minted successfully
- ✅ Gasless transaction works
- ✅ Metadata stored on IPFS
- ✅ Transaction confirmed <30 seconds
- ✅ Database updated correctly

---

#### 4.2 Attestation Registry

**Description**: Store verification attestations on-chain.

**Requirements**:
- Store attestation records
- Link to SBT
- Store verification score
- Store issuer (gym or LulaX)
- Query attestations

**Technical Specs**:
- **Contract**: AttestationRegistry.sol
- **Storage**: Mapping of attestation ID to attestation data
- **Fields**: issuer, recipient, badgeId, timestamp, CID, score
- **Access Control**: Role-based (issuer role)

**Acceptance Criteria**:
- ✅ Attestations stored correctly
- ✅ Query functionality works
- ✅ Access control enforced
- ✅ Gas costs optimized

---

### 5. User Dashboard

#### 5.1 Workout History

**Description**: Display user's workout history with verification status.

**Requirements**:
- List of all workouts
- Verification status (verified, pending, rejected)
- Workout details (date, duration, type)
- SBT link (if verified)
- Filtering and sorting

**Technical Specs**:
- **Data Source**: Database (workouts table)
- **Pagination**: 20 items per page
- **Filters**: Date range, status, type
- **Sort**: Date (newest first)

**UI Components**:
- Workout list (cards)
- Status badges
- SBT links
- Filter controls
- Pagination

**Acceptance Criteria**:
- ✅ All workouts displayed
- ✅ Status accurate
- ✅ Filtering works
- ✅ Pagination works
- ✅ Load time <2 seconds

---

#### 5.2 Credentials Display

**Description**: Display all user's SBT credentials.

**Requirements**:
- List of all SBTs
- Credential details (badge, date, issuer)
- On-chain verification link
- Share functionality
- Export functionality

**Technical Specs**:
- **Data Source**: Database + blockchain queries
- **Display**: Card layout with badge images
- **Verification**: Link to PolygonScan
- **Share**: Verifiable link generation

**Acceptance Criteria**:
- ✅ All SBTs displayed
- ✅ Details accurate
- ✅ Verification links work
- ✅ Share functionality works
- ✅ Export works

---

### 6. Gym Admin Portal

#### 6.1 Member Management

**Description**: View and manage gym members using LulaX.

**Requirements**:
- Member list
- Member details (engagement, credentials)
- Member search and filters
- Member communication
- Export member data

**Technical Specs**:
- **Data Source**: Database (members table)
- **Filters**: Name, status, engagement level
- **Export**: CSV format

**Acceptance Criteria**:
- ✅ Member list loads correctly
- ✅ Search works
- ✅ Filters work
- ✅ Export works
- ✅ Data accurate

---

#### 6.2 Verification Review

**Description**: Review flagged verification events.

**Requirements**:
- List of flagged verifications
- Verification details (data, score, reasons)
- Approve/reject actions
- Bulk actions
- Review history

**Technical Specs**:
- **Data Source**: Database (flagged_verifications table)
- **Actions**: Approve, reject, request more info
- **Bulk Actions**: Approve/reject multiple

**Acceptance Criteria**:
- ✅ Flagged verifications displayed
- ✅ Details accurate
- ✅ Approve/reject works
- ✅ Bulk actions work
- ✅ History tracked

---

## Future Features

### 7. Enhanced AI Verification

#### 7.1 ML Model

**Description**: Supervised learning model for verification.

**Requirements**:
- Training data collection
- Model training pipeline
- Model versioning
- A/B testing framework
- Model deployment

**Technical Specs**:
- **Framework**: PyTorch or TensorFlow
- **Architecture**: Neural network (to be determined)
- **Training**: Supervised learning on labeled data
- **Evaluation**: Accuracy, precision, recall, F1

**Acceptance Criteria**:
- ✅ Model accuracy >90%
- ✅ Training pipeline works
- ✅ Versioning implemented
- ✅ A/B testing works
- ✅ Deployment automated

---

#### 7.2 Pose Analysis

**Description**: Video-based form verification (opt-in).

**Requirements**:
- Video upload (opt-in)
- Pose detection (Mediapipe/BlazePose)
- Form analysis
- Rep counting
- Privacy controls

**Technical Specs**:
- **Library**: Mediapipe or BlazePose
- **Processing**: Server-side GPU
- **Storage**: Encrypted, user-controlled
- **Privacy**: Opt-in only, user consent

**Acceptance Criteria**:
- ✅ Pose detection works
- ✅ Form analysis accurate
- ✅ Rep counting accurate
- ✅ Privacy controls work
- ✅ Opt-in flow clear

---

### 8. Brand Marketplace

#### 8.1 Rewards Platform

**Description**: Brands offer rewards to verified athletes.

**Requirements**:
- Brand registration
- Campaign creation
- Reward distribution
- Analytics dashboard
- API access

**Technical Specs**:
- **Campaign Types**: Discount codes, vouchers, products
- **Targeting**: Credential-based (SBT requirements)
- **Distribution**: Automated via API
- **Analytics**: Campaign performance metrics

**Acceptance Criteria**:
- ✅ Brand registration works
- ✅ Campaigns created successfully
- ✅ Rewards distributed correctly
- ✅ Analytics accurate
- ✅ API functional

---

### 9. Corporate Wellness Features

#### 9.1 HR Integration

**Description**: API integration with HR systems.

**Requirements**:
- API endpoints for HR systems
- Employee data sync
- Authentication (OAuth, API keys)
- Webhook support
- Documentation

**Technical Specs**:
- **API**: REST API
- **Authentication**: OAuth 2.0, API keys
- **Endpoints**: Employee sync, participation data
- **Webhooks**: Real-time updates

**Acceptance Criteria**:
- ✅ API endpoints functional
- ✅ Employee sync works
- ✅ Authentication secure
- ✅ Webhooks deliver
- ✅ Documentation complete

---

#### 9.2 Compliance Reporting

**Description**: Automated compliance reports for corporate wellness.

**Requirements**:
- Report generation
- Compliance metrics
- PDF export
- Scheduled reports
- Custom report templates

**Technical Specs**:
- **Format**: PDF, CSV
- **Metrics**: Participation rate, verification rate, engagement
- **Scheduling**: Cron jobs
- **Templates**: Customizable

**Acceptance Criteria**:
- ✅ Reports generated correctly
- ✅ Metrics accurate
- ✅ Export works
- ✅ Scheduling works
- ✅ Templates customizable

---

## API Specifications

### Workout Verification API

**Endpoint**: `POST /api/v1/workouts/verify`

**Request**:
```json
{
  "workout_id": "uuid",
  "heart_rate_data": [...],
  "motion_data": [...],
  "gym_check_in": {
    "gym_id": "uuid",
    "timestamp": "ISO 8601"
  },
  "duration": 1800
}
```

**Response**:
```json
{
  "verification_id": "uuid",
  "score": 0.92,
  "status": "verified",
  "sbt_id": "token_id",
  "attestation_id": "uuid"
}
```

---

## Data Models

### Workout Schema

```typescript
interface Workout {
  id: string;
  user_id: string;
  workout_type: string;
  start_time: Date;
  end_time: Date;
  duration: number; // seconds
  heart_rate_data: HeartRateData[];
  motion_data: MotionData[];
  gym_check_in?: GymCheckIn;
  verification_score?: number;
  verification_status: 'pending' | 'verified' | 'rejected';
  sbt_id?: string;
  created_at: Date;
  updated_at: Date;
}
```

### SBT Metadata Schema

```json
{
  "name": "Verified Workout",
  "description": "30-minute verified workout at Gold's Gym",
  "image": "ipfs://...",
  "attributes": [
    {
      "trait_type": "Duration",
      "value": "30 minutes"
    },
    {
      "trait_type": "Verification Score",
      "value": "0.92"
    },
    {
      "trait_type": "Gym",
      "value": "Gold's Gym"
    }
  ],
  "proof_cid": "ipfs://..."
}
```

---

*Feature specifications will be updated as features are developed and refined.*

