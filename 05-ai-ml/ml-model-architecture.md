# LulaX ML Model Architecture

## Model Selection Rationale

### Requirements
- **Binary Classification**: Verify or reject workout
- **Real-Time Inference**: <5 seconds per workout
- **Explainability**: Provide reasons for decisions
- **Accuracy**: >90% accuracy
- **Robustness**: Handle missing data

### Selected Architecture
- **Neural Network**: Feedforward neural network
- **Framework**: PyTorch
- **Input**: 20+ features
- **Output**: Binary classification (0-1 score)

---

## Architecture Diagrams

### Model Architecture

```mermaid
graph TD
    A[Input Features<br/>20+ features] --> B[Linear Layer 1<br/>128 neurons]
    B --> C[Batch Normalization]
    C --> D[ReLU Activation]
    D --> E[Dropout 0.3]
    E --> F[Linear Layer 2<br/>64 neurons]
    F --> G[Batch Normalization]
    G --> H[ReLU Activation]
    H --> I[Dropout 0.3]
    I --> J[Linear Layer 3<br/>32 neurons]
    J --> K[ReLU Activation]
    K --> L[Linear Layer 4<br/>1 neuron]
    L --> M[Sigmoid Activation]
    M --> N[Output Score<br/>0-1]
```

### Training Pipeline

```mermaid
flowchart TD
    A[Raw Workout Data] --> B[Data Preprocessing]
    B --> C[Feature Extraction]
    C --> D[Train/Val/Test Split]
    D --> E[DataLoader]
    E --> F[Neural Network]
    F --> G[Loss Calculation]
    G --> H[Backpropagation]
    H --> I[Model Update]
    I --> J{Converged?}
    J -->|No| E
    J -->|Yes| K[Model Evaluation]
    K --> L[Model Deployment]
```

---

## Input/Output Specifications

### Input Features

```python
input_features = {
    # Heart rate features (5)
    'hr_avg': float,
    'hr_max': float,
    'hr_min': float,
    'hr_std': float,
    'hr_zone_3_plus_time': float,  # seconds in zone 3+
    
    # Motion features (5)
    'steps': int,
    'cadence': float,  # steps per minute
    'distance': float,  # meters
    'speed': float,  # m/s
    'acceleration_variance': float,
    
    # Temporal features (4)
    'duration': int,  # seconds
    'hour': int,  # 0-23
    'day_of_week': int,  # 0-6
    'time_since_last_workout': float,  # hours
    
    # Location features (3)
    'gym_check_in': int,  # 0 or 1
    'location_match': int,  # 0 or 1
    'distance_from_gym': float,  # meters
    
    # Contextual features (3)
    'historical_pattern_match': float,  # 0-1
    'consistency_score': float,  # 0-1
    'anomaly_score': float,  # 0-1
}
```

### Output

```python
output = {
    'score': float,  # 0-1 verification score
    'prediction': int,  # 0 (reject) or 1 (verify)
    'confidence': float,  # Model confidence
}
```

---

## Training Data Requirements

### Data Collection

#### Positive Examples (Verified Workouts)
- **Minimum**: 10,000 verified workouts
- **Sources**: Gym-verified workouts, manually reviewed
- **Distribution**: Diverse workout types, times, users

#### Negative Examples (Rejected Workouts)
- **Minimum**: 5,000 rejected workouts
- **Sources**: Flagged workouts, synthetic anomalies
- **Distribution**: Various fraud patterns

### Data Quality

- **Completeness**: >80% feature completeness
- **Accuracy**: Manually verified labels
- **Balance**: 2:1 positive to negative ratio
- **Diversity**: Diverse users, workouts, times

---

## Evaluation Metrics

### Metrics

#### Accuracy
```python
accuracy = (TP + TN) / (TP + TN + FP + FN)
```

#### Precision
```python
precision = TP / (TP + FP)
```

#### Recall
```python
recall = TP / (TP + FN)
```

#### F1 Score
```python
f1 = 2 * (precision * recall) / (precision + recall)
```

#### ROC-AUC
```python
roc_auc = area_under_roc_curve(y_true, y_pred)
```

### Target Metrics

- **Accuracy**: >90%
- **Precision**: >85%
- **Recall**: >90%
- **F1 Score**: >87%
- **ROC-AUC**: >0.95

---

## Model Serving Architecture

### Deployment

```mermaid
graph TD
    A[Workout Service] -->|HTTP Request| B[API Gateway]
    B -->|gRPC| C[ML Inference Service]
    C --> D[Model Server<br/>TorchServe]
    D --> E[Verification Model]
    E --> F[Post-Processing]
    F --> G[Response]
    G --> B
    B --> A
```

### TorchServe Setup

```python
# Model handler
class VerificationHandler(BaseHandler):
    def initialize(self, context):
        self.model = load_model('verification_model.pth')
        self.model.eval()
    
    def preprocess(self, data):
        features = extract_features(data[0])
        return torch.tensor(features)
    
    def inference(self, features):
        with torch.no_grad():
            score = self.model(features)
        return score.item()
    
    def postprocess(self, score):
        return {
            'score': score,
            'status': 'verified' if score >= 0.85 else 'flagged'
        }
```

---

## Monitoring & Retraining

### Model Monitoring

#### Metrics to Monitor
- **Prediction Distribution**: Score distribution
- **Accuracy Drift**: Accuracy over time
- **Feature Drift**: Feature distribution changes
- **Latency**: Inference time

#### Alerts
- **Accuracy Drop**: Alert if accuracy <85%
- **Latency Increase**: Alert if latency >5 seconds
- **Feature Drift**: Alert if significant drift detected

### Retraining Pipeline

```python
def retrain_model():
    # Collect new data
    new_data = collect_labeled_data(since_last_training)
    
    # Combine with existing data
    training_data = combine_datasets(existing_data, new_data)
    
    # Train new model
    new_model = train_model(training_data)
    
    # Evaluate
    metrics = evaluate_model(new_model, test_data)
    
    # A/B test
    if metrics['accuracy'] > current_model_accuracy:
        deploy_model(new_model)
    else:
        keep_current_model()
```

### Retraining Schedule
- **Weekly**: Collect new data
- **Monthly**: Retrain model
- **Quarterly**: Full model review

---

*This ML model architecture document will be updated as models are developed and improved.*

