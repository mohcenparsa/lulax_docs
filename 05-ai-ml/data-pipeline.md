# LulaX Data Pipeline

## Data Collection Flow

### Sources

1. **Wearable Devices**
   - Apple HealthKit
   - Google Fit
   - Fitbit

2. **Gym Check-Ins**
   - QR code scans
   - Location data

3. **User Interactions**
   - App usage
   - Verification reviews

### Collection Process

```mermaid
flowchart TD
    A[Wearable Device] -->|OAuth Sync| B[Data Ingestion Service]
    C[Gym QR Check-In] -->|API Call| B
    B --> D[Data Validation]
    D --> E[Data Normalization]
    E --> F[PostgreSQL]
    E --> G[Data Lake S3]
    F --> H[Real-Time Processing]
    G --> I[Batch Processing]
```

---

## Data Preprocessing

### Normalization

```python
def normalize_workout_data(raw_data: dict) -> dict:
    normalized = {
        'user_id': raw_data['user_id'],
        'start_time': parse_timestamp(raw_data['start_time']),
        'end_time': parse_timestamp(raw_data['end_time']),
        'duration': calculate_duration(raw_data),
        'heart_rate': normalize_heart_rate(raw_data['heart_rate']),
        'motion': normalize_motion(raw_data['motion']),
        'location': normalize_location(raw_data['location']),
    }
    return normalized
```

### Data Cleaning

```python
def clean_data(data: dict) -> dict:
    # Remove outliers
    data = remove_outliers(data)
    
    # Handle missing values
    data = impute_missing_values(data)
    
    # Validate ranges
    data = validate_ranges(data)
    
    return data
```

---

## Feature Engineering

### Feature Creation

```python
def engineer_features(workout: dict) -> dict:
    features = {}
    
    # Heart rate features
    features['hr_avg'] = np.mean(workout['heart_rate'])
    features['hr_max'] = np.max(workout['heart_rate'])
    features['hr_std'] = np.std(workout['heart_rate'])
    features['hr_zones'] = calculate_hr_zones(workout['heart_rate'])
    
    # Motion features
    features['cadence'] = workout['steps'] / (workout['duration'] / 60)
    features['speed'] = workout['distance'] / workout['duration']
    
    # Temporal features
    features['hour'] = workout['start_time'].hour
    features['day_of_week'] = workout['start_time'].weekday()
    
    # Contextual features
    features['consistency_score'] = calculate_consistency(workout)
    features['anomaly_score'] = calculate_anomaly(workout)
    
    return features
```

### Feature Selection

```python
from sklearn.feature_selection import SelectKBest, f_classif

def select_features(X, y, k=20):
    selector = SelectKBest(f_classif, k=k)
    X_selected = selector.fit_transform(X, y)
    return X_selected, selector.get_support()
```

---

## Data Validation

### Validation Rules

```python
def validate_workout(workout: dict) -> tuple[bool, list]:
    errors = []
    
    # Duration validation
    if workout['duration'] < 60:  # Minimum 1 minute
        errors.append("Duration too short")
    
    if workout['duration'] > 14400:  # Maximum 4 hours
        errors.append("Duration too long")
    
    # Heart rate validation
    if workout['heart_rate']['max'] > 220:
        errors.append("Heart rate too high")
    
    if workout['heart_rate']['min'] < 30:
        errors.append("Heart rate too low")
    
    # Location validation
    if workout['location']['gym_check_in'] and not workout['location']['verified']:
        errors.append("Gym check-in not verified")
    
    return len(errors) == 0, errors
```

---

## Data Storage Strategy

### Storage Tiers

#### Hot Storage (PostgreSQL)
- **Recent Data**: Last 90 days
- **Frequently Accessed**: Active workouts, verifications
- **Real-Time Queries**: Dashboard, analytics

#### Warm Storage (S3)
- **Historical Data**: 90 days - 2 years
- **Batch Processing**: ML training, analytics
- **Backup**: Database backups

#### Cold Storage (S3 Glacier)
- **Archive Data**: >2 years
- **Compliance**: Long-term retention
- **Rarely Accessed**: Historical analysis

### Data Retention

```python
RETENTION_POLICY = {
    'workouts': {
        'hot': 90,  # days
        'warm': 730,  # days
        'cold': 2555,  # days (7 years)
    },
    'verifications': {
        'hot': 180,  # days
        'warm': 730,  # days
        'cold': 2555,  # days
    },
    'raw_data': {
        'hot': 30,  # days
        'warm': 90,  # days
        'cold': 365,  # days
    }
}
```

---

## Pipeline Orchestration

### Apache Airflow DAG

```python
from airflow import DAG
from airflow.operators.python import PythonOperator

dag = DAG(
    'lulax_data_pipeline',
    schedule_interval='@hourly',
    default_args={'owner': 'data-team'}
)

def ingest_data():
    # Ingest from wearables
    pass

def process_data():
    # Process and normalize
    pass

def validate_data():
    # Validate data quality
    pass

def store_data():
    # Store in database and S3
    pass

ingest_task = PythonOperator(
    task_id='ingest_data',
    python_callable=ingest_data,
    dag=dag
)

process_task = PythonOperator(
    task_id='process_data',
    python_callable=process_data,
    dag=dag
)

validate_task = PythonOperator(
    task_id='validate_data',
    python_callable=validate_data,
    dag=dag
)

store_task = PythonOperator(
    task_id='store_data',
    python_callable=store_data,
    dag=dag
)

ingest_task >> process_task >> validate_task >> store_task
```

---

## Data Quality Monitoring

### Quality Metrics

```python
def calculate_data_quality(data: pd.DataFrame) -> dict:
    quality = {
        'completeness': calculate_completeness(data),
        'accuracy': calculate_accuracy(data),
        'consistency': calculate_consistency(data),
        'timeliness': calculate_timeliness(data),
        'validity': calculate_validity(data),
    }
    return quality
```

### Monitoring Dashboard

- **Completeness**: % of missing values
- **Accuracy**: Data accuracy checks
- **Consistency**: Data consistency across sources
- **Timeliness**: Data freshness
- **Validity**: Data validation pass rate

### Alerts

- **Completeness <80%**: Alert data team
- **Accuracy <95%**: Alert data team
- **Timeliness >1 hour**: Alert data team

---

*This data pipeline document will be updated as the pipeline evolves.*

