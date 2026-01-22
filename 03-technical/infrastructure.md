# LulaX Infrastructure

## Cloud Architecture

### AWS Architecture

```
Internet
  ↓
AWS CloudFront (CDN)
  ↓
AWS Application Load Balancer
  ↓
┌─────────────────────────────────────┐
│  ECS/EKS Cluster (Production)      │
│  ┌──────────┐  ┌──────────┐        │
│  │ API      │  │ Workout   │        │
│  │ Service  │  │ Service   │        │
│  │ (3x)     │  │ (3x)      │        │
│  └──────────┘  └──────────┘        │
│  ┌──────────┐  ┌──────────┐        │
│  │ Verify   │  │ Blockchain│        │
│  │ Service  │  │ Service  │        │
│  │ (2x)     │  │ (2x)     │        │
│  └──────────┘  └──────────┘        │
└─────────────────────────────────────┘
  ↓
┌─────────────────────────────────────┐
│  Data Layer                        │
│  ┌──────────┐  ┌──────────┐        │
│  │ PostgreSQL│  │ Redis    │        │
│  │ (RDS)     │  │ (ElastiCache)     │
│  │ Primary + │  │ (Cluster)       │
│  │ Replicas  │  │                  │
│  └──────────┘  └──────────┘        │
│  ┌──────────┐                       │
│  │ S3       │                       │
│  │ (Storage)│                       │
│  └──────────┘                       │
└─────────────────────────────────────┘
```

### Service Breakdown

#### Compute
- **ECS/EKS**: Container orchestration
- **EC2**: GPU instances for ML inference
- **Lambda**: Serverless functions (future)

#### Database
- **RDS PostgreSQL**: Primary database
- **Read Replicas**: 2-3 read replicas
- **ElastiCache Redis**: Caching layer

#### Storage
- **S3**: File storage, backups
- **EFS**: Shared file system (if needed)

#### Networking
- **VPC**: Isolated network
- **Subnets**: Public and private subnets
- **Security Groups**: Firewall rules
- **NAT Gateway**: Outbound internet access

---

## Containerization Strategy

### Docker Images

#### API Services
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

#### ML Services
```dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]
```

### Container Registry
- **AWS ECR**: Container image registry
- **Image Scanning**: Security scanning
- **Image Tags**: Version tags, latest

### Orchestration
- **Kubernetes** (future) or **ECS**
- **Service Discovery**: Internal DNS
- **Load Balancing**: Internal load balancer
- **Auto-Scaling**: Based on CPU, memory, request rate

---

## CI/CD Pipeline

### GitHub Actions Workflow

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run tests
        run: npm test
  
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build Docker image
        run: docker build -t lulax-api .
      - name: Push to ECR
        run: |
          aws ecr get-login-password | docker login --username AWS --password-stdin $ECR_REGISTRY
          docker push $ECR_REGISTRY/lulax-api:latest
  
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to ECS
        run: |
          aws ecs update-service --cluster lulax --service api-service --force-new-deployment
```

### Deployment Strategy
- **Blue-Green Deployment**: Zero-downtime deployments
- **Canary Deployment**: Gradual rollout (future)
- **Rollback**: Automatic rollback on failure

---

## Monitoring & Logging

### Monitoring Stack

#### Metrics
- **CloudWatch**: AWS service metrics
- **Datadog**: Application metrics, APM
- **Custom Metrics**: Business metrics (SBTs minted, verifications)

#### Logging
- **CloudWatch Logs**: Centralized logging
- **ELK Stack**: Advanced log analysis (future)
- **Structured Logging**: JSON format

#### Alerting
- **PagerDuty**: Critical alerts, on-call
- **Slack**: Warning alerts, notifications
- **Email**: Summary reports

### Key Metrics

#### Application Metrics
- Request rate, error rate, latency
- API endpoint performance
- Database query performance
- Cache hit rate

#### Infrastructure Metrics
- CPU, memory, disk usage
- Network throughput
- Container health

#### Business Metrics
- SBTs minted per day
- Verifications per day
- Active users
- Gym partnerships

---

## Disaster Recovery

### Backup Strategy

#### Database Backups
- **Automated Backups**: Daily backups, 30-day retention
- **Point-in-Time Recovery**: 7-day PITR window
- **Cross-Region Backups**: Weekly backups to secondary region

#### File Backups
- **S3 Versioning**: Enable versioning
- **S3 Lifecycle**: Move to Glacier after 90 days
- **Cross-Region Replication**: Replicate to secondary region

### Recovery Objectives
- **RTO (Recovery Time Objective)**: <4 hours
- **RPO (Recovery Point Objective)**: <1 hour
- **Failover**: Automated failover to secondary region

### Disaster Recovery Plan
1. **Detection**: Automated monitoring detects failure
2. **Assessment**: Determine scope of failure
3. **Failover**: Switch to secondary region
4. **Recovery**: Restore services
5. **Validation**: Verify system functionality
6. **Communication**: Notify stakeholders

---

## Cost Optimization

### Cost Breakdown (Estimated)

#### Compute
- **ECS/EKS**: $500-1,000/month
- **EC2 (ML)**: $300-500/month
- **Lambda**: $50-100/month

#### Database
- **RDS PostgreSQL**: $200-400/month
- **ElastiCache Redis**: $100-200/month

#### Storage
- **S3**: $50-100/month
- **Backups**: $20-50/month

#### Networking
- **Data Transfer**: $50-200/month
- **CloudFront**: $30-100/month

#### Total Estimated: $1,300-2,650/month

### Optimization Strategies
- **Reserved Instances**: 1-3 year commitments for stable workloads
- **Spot Instances**: For non-critical workloads
- **Auto-Scaling**: Scale down during low traffic
- **Caching**: Reduce database load
- **CDN**: Reduce origin server load

---

## Security Infrastructure

### Network Security
- **VPC**: Isolated network
- **Security Groups**: Firewall rules
- **WAF**: Web Application Firewall
- **DDoS Protection**: AWS Shield

### Access Control
- **IAM**: Role-based access control
- **MFA**: Multi-factor authentication
- **Secrets Management**: AWS Secrets Manager
- **Key Management**: AWS KMS

### Compliance
- **Encryption**: At rest and in transit
- **Audit Logging**: CloudTrail
- **Compliance**: SOC 2, GDPR, UAE compliance

---

*This infrastructure document will be updated as the system scales and evolves.*

