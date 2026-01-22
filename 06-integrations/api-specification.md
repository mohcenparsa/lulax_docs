# LulaX API Specification

## Overview

LulaX provides a RESTful API for integrating with the platform. All endpoints use HTTPS and require authentication.

**Base URL**: `https://api.lulax.io/v1`

---

## Authentication & Authorization

### Authentication

All API requests require a JWT token in the Authorization header:

```
Authorization: Bearer <token>
```

### Obtaining a Token

```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response**:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "wallet_address": "0x..."
  }
}
```

### API Keys (For Partners)

For partner integrations, use API keys:

```
X-API-Key: <api_key>
```

---

## REST API Endpoints

### Authentication

#### POST /auth/register
Register a new user.

**Request**:
```json
{
  "email": "user@example.com",
  "password": "password123",
  "first_name": "John",
  "last_name": "Doe"
}
```

**Response**: `201 Created`
```json
{
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "wallet_address": "0x..."
  }
}
```

#### POST /auth/login
Login and get JWT token.

**Request**:
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response**: `200 OK`
```json
{
  "token": "jwt_token",
  "user": { ... }
}
```

---

### Workouts

#### POST /workouts/sync
Sync workout data from wearable.

**Request**:
```json
{
  "workout_type": "running",
  "start_time": "2025-01-15T10:00:00Z",
  "end_time": "2025-01-15T10:30:00Z",
  "heart_rate_data": [
    { "timestamp": "2025-01-15T10:00:00Z", "bpm": 120 },
    { "timestamp": "2025-01-15T10:05:00Z", "bpm": 135 }
  ],
  "motion_data": {
    "steps": 5000,
    "distance": 5000,
    "cadence": 160
  }
}
```

**Response**: `201 Created`
```json
{
  "workout_id": "uuid",
  "status": "pending_verification"
}
```

#### GET /workouts
Get user's workout history.

**Query Parameters**:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20)
- `status`: Filter by status (verified, pending, rejected)
- `start_date`: Start date (ISO 8601)
- `end_date`: End date (ISO 8601)

**Response**: `200 OK`
```json
{
  "workouts": [
    {
      "id": "uuid",
      "workout_type": "running",
      "start_time": "2025-01-15T10:00:00Z",
      "duration": 1800,
      "verification_status": "verified",
      "verification_score": 0.92,
      "sbt_id": "token_id"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100
  }
}
```

#### GET /workouts/:id
Get workout details.

**Response**: `200 OK`
```json
{
  "id": "uuid",
  "workout_type": "running",
  "start_time": "2025-01-15T10:00:00Z",
  "end_time": "2025-01-15T10:30:00Z",
  "duration": 1800,
  "heart_rate_data": [...],
  "motion_data": {...},
  "verification_status": "verified",
  "verification_score": 0.92,
  "sbt_id": "token_id"
}
```

---

### Verification

#### POST /verification/verify
Request verification for a workout.

**Request**:
```json
{
  "workout_id": "uuid"
}
```

**Response**: `200 OK`
```json
{
  "verification_id": "uuid",
  "score": 0.92,
  "status": "verified",
  "sbt_id": "token_id"
}
```

#### GET /verification/:id
Get verification details.

**Response**: `200 OK`
```json
{
  "id": "uuid",
  "workout_id": "uuid",
  "score": 0.92,
  "status": "verified",
  "features": {...},
  "reasons": ["Heart rate in zone 3+", "Gym check-in verified"]
}
```

---

### Blockchain

#### POST /blockchain/mint-sbt
Mint SBT for verified workout.

**Request**:
```json
{
  "workout_id": "uuid",
  "verification_id": "uuid"
}
```

**Response**: `200 OK`
```json
{
  "sbt_id": "token_id",
  "tx_hash": "0x...",
  "status": "pending"
}
```

#### GET /blockchain/sbt/:id
Get SBT details.

**Response**: `200 OK`
```json
{
  "token_id": "token_id",
  "contract_address": "0x...",
  "owner": "0x...",
  "metadata_cid": "ipfs://...",
  "attestation_id": "uuid"
}
```

---

### Gyms

#### POST /gyms/check-in
Check in at gym using QR code.

**Request**:
```json
{
  "qr_code_data": "gym_id:location_id:timestamp",
  "latitude": 40.7128,
  "longitude": -74.0060
}
```

**Response**: `200 OK`
```json
{
  "check_in_id": "uuid",
  "gym_id": "uuid",
  "check_in_time": "2025-01-15T10:00:00Z",
  "location_verified": true
}
```

#### GET /gyms/:id
Get gym details.

**Response**: `200 OK`
```json
{
  "id": "uuid",
  "name": "Gold's Gym",
  "address": "123 Main St",
  "latitude": 40.7128,
  "longitude": -74.0060
}
```
---

## Error Handling

### Error Response Format

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {}
  }
}
```

### Error Codes

- `400 Bad Request`: Invalid request data
- `401 Unauthorized`: Invalid or missing token
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: Resource not found
- `429 Too Many Requests`: Rate limit exceeded
- `500 Internal Server Error`: Server error

---

## Rate Limiting

### Limits

- **Authenticated Users**: 100 requests/minute
- **API Keys**: 1000 requests/minute
- **IP-based**: 50 requests/minute

### Headers

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640995200
```

---

## Versioning Strategy

### API Versioning

- **URL Versioning**: `/api/v1/...`
- **Header Versioning**: `X-API-Version: 1`

### Deprecation

- **Notice Period**: 6 months
- **Deprecation Header**: `X-API-Deprecated: true`
- **Sunset Date**: `Sunset: <date>`

---

## Webhook Specifications

### Webhook Events

- `workout.verified`: Workout verified
- `sbt.minted`: SBT minted
- `verification.flagged`: Verification flagged for review

### Webhook Payload

```json
{
  "event": "workout.verified",
  "timestamp": "2025-01-15T10:00:00Z",
  "data": {
    "workout_id": "uuid",
    "verification_score": 0.92,
    "sbt_id": "token_id"
  }
}
```

### Webhook Security

- **Signature**: HMAC-SHA256 signature
- **Header**: `X-Webhook-Signature`
- **Verification**: Verify signature on receipt

---

## SDK Documentation

### JavaScript/TypeScript SDK

```typescript
import { LulaXClient } from '@lulax/sdk'

const client = new LulaXClient({
  apiKey: 'your_api_key',
  baseURL: 'https://api.lulax.io/v1'
})

// Sync workout
const workout = await client.workouts.sync({
  workout_type: 'running',
  start_time: new Date(),
  // ...
})

// Get workout history
const workouts = await client.workouts.list({
  page: 1,
  limit: 20
})
```

---

*This API specification will be updated as endpoints are added and modified.*

