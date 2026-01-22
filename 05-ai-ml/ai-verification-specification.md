# LulaX AI Verification Specification

## Verification System Overview

LulaX uses AI-powered verification to validate fitness workouts, combining rule-based heuristics with machine learning models to detect anomalies and ensure workout authenticity.

---

## Data Ingestion Pipeline

### Data Sources

1. **Wearable Devices**
   - Apple HealthKit (heart rate, steps, workouts)
   - Google Fit (activity data, heart rate)
   - Fitbit (activity, heart rate, location)

2. **Gym Check-In**
   - QR code scan
   - Location verification (GPS)
   - Timestamp

3. **User Context**
   - Historical workout patterns
   - User profile (age, fitness level)
   - Previous verification scores

### Data Normalization

```typescript
interface NormalizedWorkout {
  user_id: string
  start_time: Date
  end_time: Date
  duration: number // seconds
  heart_rate: {
    average: number
    max: number
    min: number
    zones: number[] // time in each zone
  }
  motion: {
    steps: number
    cadence: number // steps per minute
    distance: number // meters
    speed: number // m/s
  }
  location: {
    gym_id?: string
    latitude?: number
    longitude?: number
    verified: boolean
  }
}
```

---

## Feature Extraction Pipeline

### Features Extracted

#### 1. Heart Rate Features
- **Average HR**: Average heart rate during workout
- **Max HR**: Maximum heart rate
- **HR Zones**: Time spent in each zone (1-5)
- **HR Variability**: Standard deviation of HR
- **HR Trend**: Increasing, decreasing, or stable

#### 2. Motion Features
- **Step Count**: Total steps
- **Cadence**: Steps per minute
- **Distance**: Total distance (meters)
- **Speed**: Average speed (m/s)
- **Acceleration**: Changes in speed

#### 3. Temporal Features
- **Duration**: Workout duration (seconds)
- **Time of Day**: Hour of workout
- **Day of Week**: Day of week
- **Time Since Last Workout**: Hours since last workout

#### 4. Location Features
- **Gym Check-In**: Boolean (checked in at gym)
- **Location Match**: GPS matches gym location
- **Distance from Gym**: Distance from known gym location

#### 5. Contextual Features
- **Historical Pattern**: Matches user's typical workout pattern
- **Consistency Score**: Consistency with previous workouts
- **Anomaly Score**: Deviation from normal patterns

### Feature Extraction Code

```python
import numpy as np
import pandas as pd

def extract_features(workout_data: dict) -> dict:
    features = {}
    
    # Heart rate features
    hr_data = workout_data['heart_rate']
    features['hr_avg'] = np.mean(hr_data)
    features['hr_max'] = np.max(hr_data)
    features['hr_min'] = np.min(hr_data)
    features['hr_std'] = np.std(hr_data)
    features['hr_zones'] = calculate_hr_zones(hr_data)
    
    # Motion features
    motion_data = workout_data['motion']
    features['steps'] = motion_data['steps']
    features['cadence'] = motion_data['steps'] / (workout_data['duration'] / 60)
    features['distance'] = motion_data['distance']
    features['speed'] = motion_data['distance'] / workout_data['duration']
    
    # Temporal features
    features['duration'] = workout_data['duration']
    features['hour'] = workout_data['start_time'].hour
    features['day_of_week'] = workout_data['start_time'].weekday()
    
    # Location features
    features['gym_check_in'] = 1 if workout_data['gym_check_in'] else 0
    features['location_match'] = 1 if workout_data['location_verified'] else 0
    
    return features
```

---

## Model Architecture

### MVP: Rule-Based Verification

#### Rules

1. **Heart Rate Zone** (30% weight)
   - HR in zone 3+ (moderate-vigorous): +0.3
   - HR in zone 1-2: +0.1
   - No HR data: 0

2. **Motion Data** (30% weight)
   - Motion data present: +0.3
   - No motion data: 0

3. **Gym Check-In** (30% weight)
   - QR check-in: +0.3
   - No check-in: 0

4. **Duration** (10% weight)
   - Duration >= 20 minutes: +0.1
   - Duration < 20 minutes: 0

#### Scoring

```python
def rule_based_verification(workout: dict) -> float:
    score = 0.0
    
    # Heart rate zone (30%)
    if workout['heart_rate']['zones'][3] > 0 or workout['heart_rate']['zones'][4] > 0:
        score += 0.3
    elif workout['heart_rate']['zones'][1] > 0 or workout['heart_rate']['zones'][2] > 0:
        score += 0.1
    
    # Motion data (30%)
    if workout['motion']['steps'] > 0:
        score += 0.3
    
    # Gym check-in (30%)
    if workout['location']['gym_check_in']:
        score += 0.3
    
    # Duration (10%)
    if workout['duration'] >= 1200:  # 20 minutes
        score += 0.1
    
    return min(score, 1.0)  # Cap at 1.0
```

### Future: ML Model

#### Model Architecture

```python
import torch
import torch.nn as nn

class VerificationModel(nn.Module):
    def __init__(self, input_dim: int):
        super().__init__()
        self.fc1 = nn.Linear(input_dim, 128)
        self.bn1 = nn.BatchNorm1d(128)
        self.fc2 = nn.Linear(128, 64)
        self.bn2 = nn.BatchNorm1d(64)
        self.fc3 = nn.Linear(64, 32)
        self.fc4 = nn.Linear(32, 1)
        self.dropout = nn.Dropout(0.3)
        self.relu = nn.ReLU()
        self.sigmoid = nn.Sigmoid()
    
    def forward(self, x):
        x = self.relu(self.bn1(self.fc1(x)))
        x = self.dropout(x)
        x = self.relu(self.bn2(self.fc2(x)))
        x = self.dropout(x)
        x = self.relu(self.fc3(x))
        x = self.sigmoid(self.fc4(x))
        return x
```

---

## Training Methodology

### Data Collection

#### Labeled Data
- **Verified Workouts**: Manually verified by gym admins
- **Rejected Workouts**: Flagged and rejected workouts
- **Synthetic Data**: Generated for edge cases

#### Data Augmentation
- **Noise Injection**: Add noise to features
- **Time Shifting**: Shift workout times
- **Feature Perturbation**: Slight changes to features

### Training Process

```python
import torch
from torch.utils.data import DataLoader

def train_model(model, train_loader, val_loader, epochs=100):
    optimizer = torch.optim.Adam(model.parameters(), lr=0.001)
    criterion = nn.BCELoss()
    
    for epoch in range(epochs):
        model.train()
        for batch in train_loader:
            features, labels = batch
            predictions = model(features)
            loss = criterion(predictions, labels)
            
            optimizer.zero_grad()
            loss.backward()
            optimizer.step()
        
        # Validation
        model.eval()
        val_loss = 0
        with torch.no_grad():
            for batch in val_loader:
                features, labels = batch
                predictions = model(features)
                val_loss += criterion(predictions, labels)
        
        print(f"Epoch {epoch}: Val Loss = {val_loss / len(val_loader)}")
```

---

## Inference Pipeline

### Real-Time Inference

```python
def verify_workout(workout_data: dict) -> dict:
    # Extract features
    features = extract_features(workout_data)
    
    # Rule-based verification (MVP)
    rule_score = rule_based_verification(workout_data)
    
    # Anomaly detection
    anomaly_score = detect_anomalies(features)
    
    # ML model (future)
    # ml_score = model(torch.tensor(features))
    
    # Combine scores
    final_score = rule_score * 0.7 + (1 - anomaly_score) * 0.3
    
    # Determine status
    if final_score >= 0.85:
        status = 'verified'
    elif final_score >= 0.70:
        status = 'flagged'
    else:
        status = 'rejected'
    
    return {
        'score': final_score,
        'status': status,
        'rule_score': rule_score,
        'anomaly_score': anomaly_score,
        'reasons': get_top_reasons(features, final_score)
    }
```

---

## Agent-Triggered Verification

### Natural Language Query Processing

The verification system can be triggered via agent interface using natural language queries.

#### Query Examples
- "Verify my workout from this morning"
- "Check my workout from yesterday"
- "Verify the run I did at 8 AM"

#### Query Processing Flow

```python
def process_agent_verification_query(query: str, user_id: str) -> dict:
    # Extract entities from natural language
    entities = extract_entities(query)
    # entities: {'workout_time': 'this morning', 'workout_type': None}
    
    # Map to workout data
    workout = find_workout_by_query(user_id, entities)
    
    # Trigger verification
    verification_result = verify_workout(workout)
    
    # Generate natural language response
    response = generate_agent_response(verification_result)
    # "I found a 30-minute run from 8:00 AM. Verification score: 0.92. Your workout is verified!"
    
    return {
        'verification': verification_result,
        'agent_response': response
    }
```

### Agent Explainability

The verification system provides explainable results for agent responses.

#### Explainability Features

```python
def generate_agent_explanation(verification_result: dict) -> str:
    score = verification_result['score']
    reasons = verification_result['reasons']
    
    if score >= 0.85:
        explanation = f"Your workout is verified! Score: {score:.2f}. "
        explanation += "Key factors: "
        explanation += ", ".join([r for r in reasons if 'match' in r.lower()])
    else:
        explanation = f"Workout flagged. Score: {score:.2f}. "
        explanation += "Issues found: "
        explanation += ", ".join(reasons[:3])
    
    return explanation
```

### Agent Integration with Verification Pipeline

```mermaid
sequenceDiagram
    participant Agent as Agent Service
    participant VS as Verification Service
    participant AI as AI Model
    participant BS as Blockchain Service

    Agent->>VS: "Verify workout from [time]"
    VS->>VS: Find workout by query
    VS->>AI: Submit for verification
    AI->>AI: Extract features, verify
    AI->>VS: Return verification result
    VS->>VS: Generate explanation
    VS->>Agent: Return result + explanation
    Agent->>Agent: Format natural language response
    Agent->>User: "Your workout is verified! Score: 0.92..."
```

---

## Model Versioning

### Version Control

```python
import mlflow

def log_model(model, version: str):
    mlflow.pytorch.log_model(
        model,
        "verification_model",
        registered_model_name="LulaXVerification",
        metadata={"version": version}
    )
```

### A/B Testing Framework

```python
def get_model_version(user_id: str) -> str:
    # A/B testing: 50% get v1, 50% get v2
    if hash(user_id) % 2 == 0:
        return "v1"
    else:
        return "v2"

def verify_with_version(workout_data: dict, version: str):
    model = load_model(version)
    return model.verify(workout_data)
```

---

## Explainability

### Top Reasons for Verification Score

```python
def get_top_reasons(features: dict, score: float) -> list:
    reasons = []
    
    if features['hr_zones'][3] == 0 and features['hr_zones'][4] == 0:
        reasons.append("Heart rate not in moderate-vigorous zone")
    
    if features['gym_check_in'] == 0:
        reasons.append("No gym check-in")
    
    if features['motion']['steps'] == 0:
        reasons.append("No motion data")
    
    if features['duration'] < 1200:
        reasons.append("Workout duration less than 20 minutes")
    
    return reasons[:3]  # Top 3 reasons
```

### Human-Readable Explanations

```python
def generate_explanation(verification_result: dict) -> str:
    score = verification_result['score']
    reasons = verification_result['reasons']
    
    if score >= 0.85:
        return f"Workout verified! Score: {score:.2f}"
    else:
        explanation = f"Workout flagged. Score: {score:.2f}. Reasons: "
        explanation += ", ".join(reasons)
        return explanation
```

---

*This AI verification specification will be updated as models are developed and improved.*

