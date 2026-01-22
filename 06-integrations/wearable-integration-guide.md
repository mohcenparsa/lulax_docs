# LulaX Wearable Integration Guide

## Overview

This guide covers integrating wearable devices (Apple HealthKit, Google Fit, Fitbit) with LulaX.

---

## Apple HealthKit Integration

### Setup

#### 1. Enable HealthKit

In Xcode, enable HealthKit capability:
- Target → Signing & Capabilities → + Capability → HealthKit

#### 2. Request Permissions

```swift
import HealthKit

let healthStore = HKHealthStore()

let readTypes: Set<HKObjectType> = [
    HKObjectType.quantityType(forIdentifier: .heartRate)!,
    HKObjectType.quantityType(forIdentifier: .stepCount)!,
    HKObjectType.workoutType()
]

healthStore.requestAuthorization(toShare: nil, read: readTypes) { success, error in
    if success {
        // Authorization granted
    }
}
```

### Data Sync

#### Read Workout Data

```swift
let workoutType = HKObjectType.workoutType()
let predicate = HKQuery.predicateForSamples(
    withStart: startDate,
    end: endDate,
    options: .strictStartDate
)

let query = HKSampleQuery(
    sampleType: workoutType,
    predicate: predicate,
    limit: HKObjectQueryNoLimit,
    sortDescriptors: nil
) { query, samples, error in
    guard let workouts = samples as? [HKWorkout] else { return }
    
    for workout in workouts {
        // Process workout data
        syncWorkout(workout)
    }
}

healthStore.execute(query)
```

### OAuth Flow

```mermaid
sequenceDiagram
    participant App as LulaX App
    participant HK as HealthKit
    participant User as User

    App->>User: Request HealthKit access
    User->>HK: Grant permissions
    HK->>App: Authorization granted
    App->>HK: Query workout data
    HK->>App: Return workout data
    App->>App: Sync to backend
```

---

## Google Fit Integration

### Setup

#### 1. Create OAuth 2.0 Credentials

1. Go to Google Cloud Console
2. Create OAuth 2.0 credentials
3. Add redirect URI: `lulax://oauth/callback`

#### 2. Install SDK

```bash
npm install googleapis
```

### Authentication

```typescript
import { google } from 'googleapis'

const oauth2Client = new google.auth.OAuth2(
  CLIENT_ID,
  CLIENT_SECRET,
  REDIRECT_URI
)

// Get authorization URL
const authUrl = oauth2Client.generateAuthUrl({
  access_type: 'offline',
  scope: [
    'https://www.googleapis.com/auth/fitness.activity.read',
    'https://www.googleapis.com/auth/fitness.heart_rate.read',
    'https://www.googleapis.com/auth/fitness.location.read'
  ]
})

// Exchange code for tokens
const { tokens } = await oauth2Client.getToken(code)
oauth2Client.setCredentials(tokens)
```

### Data Sync

#### Read Activity Data

```typescript
const fitness = google.fitness('v1')

const response = await fitness.users.dataset.aggregate({
  auth: oauth2Client,
  userId: 'me',
  requestBody: {
    aggregateBy: [{
      dataTypeName: 'com.google.step_count.delta'
    }],
    bucketByTime: {
      durationMillis: 86400000 // 1 day
    },
    startTimeMillis: startTime,
    endTimeMillis: endTime
  }
})
```

### OAuth Flow Diagram

```mermaid
sequenceDiagram
    participant App as LulaX App
    participant Google as Google OAuth
    participant User as User
    participant API as Google Fit API

    App->>Google: Redirect to OAuth
    Google->>User: Login & consent
    User->>Google: Grant permissions
    Google->>App: Authorization code
    App->>Google: Exchange code for tokens
    Google->>App: Access & refresh tokens
    App->>API: Request activity data
    API->>App: Return activity data
```

---

## Fitbit Integration

### Setup

#### 1. Create Fitbit App

1. Go to Fitbit Developer Portal
2. Create new app
3. Get Client ID and Client Secret

#### 2. OAuth 2.0 Setup

```typescript
import axios from 'axios'

const fitbitAuthUrl = 'https://www.fitbit.com/oauth2/authorize'
const params = new URLSearchParams({
  client_id: CLIENT_ID,
  response_type: 'code',
  scope: 'activity heartrate location',
  redirect_uri: REDIRECT_URI
})

const authUrl = `${fitbitAuthUrl}?${params.toString()}`
```

### Authentication

```typescript
// Exchange code for tokens
const tokenResponse = await axios.post(
  'https://api.fitbit.com/oauth2/token',
  {
    client_id: CLIENT_ID,
    client_secret: CLIENT_SECRET,
    code: authorizationCode,
    grant_type: 'authorization_code',
    redirect_uri: REDIRECT_URI
  },
  {
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded'
    }
  }
)

const { access_token, refresh_token } = tokenResponse.data
```

### Data Sync

#### Read Activity Data

```typescript
const activityResponse = await axios.get(
  `https://api.fitbit.com/1/user/-/activities/date/${date}.json`,
  {
    headers: {
      'Authorization': `Bearer ${access_token}`
    }
  }
)
```

### Rate Limits

- **150 requests/hour per user**
- **Rate limit headers**: `Fitbit-Rate-Limit-Limit`, `Fitbit-Rate-Limit-Remaining`

---

## Data Mapping

### Standard Schema

```typescript
interface StandardWorkout {
  source: 'apple' | 'google' | 'fitbit'
  workout_type: string
  start_time: Date
  end_time: Date
  duration: number // seconds
  heart_rate: {
    average?: number
    max?: number
    min?: number
    data_points: Array<{
      timestamp: Date
      bpm: number
    }>
  }
  motion: {
    steps?: number
    distance?: number // meters
    cadence?: number
  }
  location?: {
    latitude: number
    longitude: number
  }
}
```

### Mapping Functions

```typescript
function mapAppleWorkout(workout: HKWorkout): StandardWorkout {
  return {
    source: 'apple',
    workout_type: workout.workoutActivityType.toString(),
    start_time: workout.startDate,
    end_time: workout.endDate,
    duration: workout.duration,
    // Map heart rate, motion, location
  }
}

function mapGoogleWorkout(workout: any): StandardWorkout {
  return {
    source: 'google',
    workout_type: workout.activityType,
    start_time: new Date(workout.startTimeMillis),
    end_time: new Date(workout.endTimeMillis),
    duration: (workout.endTimeMillis - workout.startTimeMillis) / 1000,
    // Map other fields
  }
}
```

---

## Sync Strategies

### Real-Time Sync

- **Trigger**: Workout completion
- **Frequency**: Immediate
- **Use Case**: Recent workouts

### Background Sync

- **Trigger**: Periodic (every 15 minutes)
- **Frequency**: Configurable
- **Use Case**: Catching up on missed workouts

### Manual Sync

- **Trigger**: User action
- **Frequency**: On-demand
- **Use Case**: User-initiated sync

---

## Error Handling

### Common Errors

#### 1. Authorization Denied

```typescript
if (error.code === 'AUTHORIZATION_DENIED') {
  // Request authorization again
  await requestAuthorization()
}
```

#### 2. Rate Limit Exceeded

```typescript
if (error.status === 429) {
  // Wait and retry
  await sleep(60000) // Wait 1 minute
  await retryRequest()
}
```

#### 3. Token Expired

```typescript
if (error.status === 401) {
  // Refresh token
  const newToken = await refreshToken()
  await retryRequest(newToken)
}
```

---

*This wearable integration guide will be updated as new devices are supported.*

