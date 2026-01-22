# LulaX Partner Integration Guide

## Overview

This guide covers integrating gyms, corporate wellness programs, and brands with LulaX.

---

## Gym Integration Process

### 1. Onboarding

#### Registration

```http
POST /api/v1/gyms/register
Content-Type: application/json
Authorization: Bearer <token>

{
  "name": "Gold's Gym",
  "address": "123 Main St",
  "city": "New York",
  "state": "NY",
  "postal_code": "10001",
  "latitude": 40.7128,
  "longitude": -74.0060
}
```

#### Response

```json
{
  "gym_id": "uuid",
  "admin_user_id": "uuid",
  "qr_codes": [
    {
      "location_id": "uuid",
      "qr_code_url": "https://...",
      "qr_code_data": "gym_id:location_id:..."
    }
  ]
}
```

### 2. QR Code Setup

#### Generate QR Codes

```http
POST /api/v1/gyms/:id/qr-codes
Authorization: Bearer <token>

{
  "location_name": "Main Entrance",
  "location_id": "uuid"
}
```

#### Display QR Codes

- Print QR codes
- Display at gym entrance
- Ensure visibility and accessibility

### 3. Member Management

#### View Members

```http
GET /api/v1/gyms/:id/members
Authorization: Bearer <token>
```

#### Response

```json
{
  "members": [
    {
      "user_id": "uuid",
      "name": "John Doe",
      "email": "john@example.com",
      "check_ins": 25,
      "verified_workouts": 20,
      "last_check_in": "2025-01-15T10:00:00Z"
    }
  ]
}
```

---

## Corporate Wellness Integration

### 1. API Integration

#### Employee Sync

```http
POST /api/v1/corporate/employees/sync
Content-Type: application/json
X-API-Key: <api_key>

{
  "employees": [
    {
      "employee_id": "emp_123",
      "email": "employee@company.com",
      "first_name": "Jane",
      "last_name": "Smith",
      "department": "Engineering"
    }
  ]
}
```

#### HR System Integration

```typescript
// Example: Workday integration
import { WorkdayClient } from '@lulax/workday'

const client = new WorkdayClient({
  apiKey: process.env.WORKDAY_API_KEY
})

// Sync employees
const employees = await client.getEmployees()
await lulaxClient.syncEmployees(employees)
```

### 2. Webhook Setup

#### Configure Webhooks

```http
POST /api/v1/corporate/webhooks
X-API-Key: <api_key>

{
  "url": "https://your-company.com/webhooks/lulax",
  "events": [
    "workout.verified",
    "sbt.minted",
    "employee.enrolled"
  ],
  "secret": "webhook_secret"
}
```

#### Webhook Payload

```json
{
  "event": "workout.verified",
  "timestamp": "2025-01-15T10:00:00Z",
  "data": {
    "employee_id": "emp_123",
    "workout_id": "uuid",
    "verification_score": 0.92,
    "sbt_id": "token_id"
  }
}
```

### 3. Compliance Reporting

#### Generate Report

```http
GET /api/v1/corporate/reports/compliance
X-API-Key: <api_key>

{
  "start_date": "2025-01-01",
  "end_date": "2025-01-31",
  "format": "pdf"
}
```

#### Response

- **PDF Report**: Download link
- **CSV Export**: Data export
- **Metrics**: Participation rate, verification rate, engagement

---

## Brand Integration

### 1. Marketplace Registration

#### Register Brand

```http
POST /api/v1/brands/register
Content-Type: application/json
Authorization: Bearer <token>

{
  "name": "Nike",
  "description": "Just Do It",
  "logo_url": "https://...",
  "website": "https://nike.com"
}
```

### 2. Campaign Creation

#### Create Reward Campaign

```http
POST /api/v1/brands/:id/campaigns
Authorization: Bearer <token>

{
  "name": "30-Day Challenge",
  "description": "Complete 30 verified workouts",
  "requirements": {
    "min_workouts": 30,
    "min_verification_score": 0.85,
    "timeframe_days": 30
  },
  "reward": {
    "type": "discount_code",
    "value": "SAVE20",
    "description": "20% off on all products"
  }
}
```

### 3. Analytics

#### Campaign Performance

```http
GET /api/v1/brands/:id/campaigns/:campaign_id/analytics
Authorization: Bearer <token>
```

#### Response

```json
{
  "campaign_id": "uuid",
  "total_participants": 1000,
  "completed": 500,
  "rewards_claimed": 450,
  "conversion_rate": 0.45,
  "engagement_rate": 0.50
}
```

---

## API Access for Partners

### Authentication

#### API Keys

1. **Request API Key**: Contact LulaX support
2. **Receive API Key**: Provided via secure channel
3. **Use API Key**: Include in `X-API-Key` header

```http
GET /api/v1/workouts
X-API-Key: <api_key>
```

### Rate Limits

- **Gyms**: 1000 requests/hour
- **Corporate**: 5000 requests/hour
- **Brands**: 2000 requests/hour

---

## Dashboard Access

### Gym Dashboard

- **URL**: `https://dashboard.lulax.io/gyms`
- **Features**:
  - Member management
  - Verification review
  - Analytics dashboard
  - QR code management

### Corporate Dashboard

- **URL**: `https://dashboard.lulax.io/corporate`
- **Features**:
  - Employee management
  - Compliance reports
  - Program configuration
  - Analytics

### Brand Dashboard

- **URL**: `https://dashboard.lulax.io/brands`
- **Features**:
  - Campaign management
  - Analytics
  - Reward fulfillment
  - Audience insights

---

## Support & Documentation

### Documentation

- **API Docs**: `https://docs.lulax.io/api`
- **Integration Guides**: `https://docs.lulax.io/integrations`
- **SDKs**: `https://github.com/lulax/sdks`

### Support

- **Email**: `partners@lulax.io`
- **Slack**: `#lulax-partners`
- **Support Portal**: `https://support.lulax.io`

---

*This partner integration guide will be updated as new partners are onboarded.*

