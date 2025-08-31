# Monitoring-Web - Ghibli Food Recipe Platform

A comprehensive monitoring and observability solution providing real-time system monitoring, performance analytics, alerting, and operational insights for the entire Ghibli Food Recipe application ecosystem.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Integration](#project-integration)
- [Quick Setup Guide](#quick-setup-guide)
- [Technology Stack](#technology-stack)
- [Configuration](#configuration)
- [Integration Examples](#integration-examples)
- [Development](#development)
- [Contributing](#contributing)

---

## Overview

The **Monitoring-Web** component serves as the observability and monitoring foundation for the entire Ghibli Food Recipe platform, providing comprehensive system monitoring, performance analytics, alerting mechanisms, and operational insights. This service ensures system reliability, performance optimization, and proactive issue detection across all platform components.

This solution includes real-time metrics collection, centralized logging, distributed tracing, custom dashboards, automated alerting, and performance analytics to maintain optimal system health and user experience.

---

## Features

### Core Features
- **Real-time Metrics Collection** - Prometheus-based metrics gathering from all platform services
- **Centralized Logging** - ELK stack integration for log aggregation and analysis
- **Custom Dashboards** - Grafana dashboards for system visualization and monitoring
- **Automated Alerting** - AlertManager integration with multi-channel notifications
- **Performance Analytics** - Application performance monitoring and bottleneck identification

### Advanced Features
- **Distributed Tracing** - Jaeger integration for request flow analysis across services
- **Anomaly Detection** - AI-powered anomaly detection for proactive issue identification
- **SLA Monitoring** - Service level agreement tracking and reporting
- **Capacity Planning** - Resource usage analysis and scaling recommendations
- **Business Metrics** - User engagement and application-specific KPI tracking

---

## Project Integration

This monitoring service provides observability for the entire Ghibli Food Recipe platform:

### 🎨 **Frontend Integration** (Front-End-Web)
- **Real User Monitoring** - Core Web Vitals, page load times, and user interaction tracking
- **Error Tracking** - JavaScript error monitoring and user session recording
- **Performance Metrics** - Bundle size analysis, rendering performance, and API latency
- **User Analytics** - Page views, user flows, and conversion funnel analysis

### 🔧 **Backend Integration** (Back-End-Web)
- **API Monitoring** - Endpoint response times, error rates, and throughput metrics
- **Database Performance** - Query performance, connection pooling, and transaction monitoring
- **Service Health** - Health checks, uptime monitoring, and dependency tracking
- **Business Logic Metrics** - Custom application metrics for book management and user activities

### 🗄️ **Database Integration** (Database-Web)
- **Database Metrics** - Performance monitoring, slow query detection, and resource utilization
- **Connection Monitoring** - Pool usage, connection timeouts, and deadlock detection
- **Storage Analytics** - Disk usage, backup success rates, and data growth trends
- **Query Optimization** - Performance insights and index effectiveness analysis

### 🤖 **ML Integration** (Machine-Learning-Web)
- **Model Performance** - Recommendation accuracy, inference times, and model drift detection
- **Training Metrics** - Model training progress, resource usage, and convergence tracking
- **Prediction Analytics** - Recommendation success rates and user engagement correlation
- **Resource Monitoring** - GPU/CPU utilization for ML workloads and auto-scaling triggers

### 🚀 **DevOps Integration** (DevOps-Web)
- **Infrastructure Monitoring** - Kubernetes cluster health, node performance, and resource allocation
- **Deployment Tracking** - Release monitoring, rollback detection, and deployment success rates
- **Cost Analytics** - Cloud resource costs, optimization recommendations, and budget alerts
- **Security Monitoring** - Container vulnerability scanning and security event correlation

---

## Quick Setup Guide

### Prerequisites
- **Docker & Docker Compose** for containerized monitoring stack
- **Kubernetes** cluster (for production monitoring)
- **Prometheus** for metrics collection
- **Grafana** for visualization
- **Elasticsearch** for log storage

### Local Development Setup

1. **Clone and Configure Environment**
   ```bash
   cd Monitoring-Web/Ghibli-Food-Monitoring
   cp .env.example .env
   ```
   
   Configure the following variables:
   ```env
   # Environment
   ENVIRONMENT=development
   
   # Prometheus Configuration
   PROMETHEUS_PORT=9090
   PROMETHEUS_RETENTION=30d
   
   # Grafana Configuration
   GRAFANA_PORT=3000
   GRAFANA_ADMIN_PASSWORD=admin123
   
   # Elasticsearch Configuration
   ELASTICSEARCH_PORT=9200
   ELASTICSEARCH_HEAP_SIZE=1g
   
   # AlertManager Configuration
   ALERTMANAGER_PORT=9093
   ALERT_EMAIL=alerts@yourdomain.com
   
   # Service Discovery
   BACKEND_API_URL=http://localhost:5000
   ML_SERVICE_URL=http://localhost:8001
   DATABASE_URL=postgresql://localhost:5432/ghibli_food_db
   ```

2. **Start Monitoring Stack**
   ```bash
   # Start all monitoring services
   docker-compose up -d
   ```

3. **Verify Services**
   ```bash
   # Check service status
   docker-compose ps
   
   # Access monitoring interfaces
   curl http://localhost:9090        # Prometheus
   curl http://localhost:3000        # Grafana (admin/admin123)
   curl http://localhost:9200        # Elasticsearch
   curl http://localhost:5601        # Kibana
   ```

### Production Setup

1. **Deploy to Kubernetes**
   ```bash
   # Apply monitoring namespace
   kubectl apply -f kubernetes/namespace.yaml
   
   # Deploy Prometheus stack
   helm install prometheus prometheus-community/kube-prometheus-stack \
     --namespace monitoring \
     --values helm/prometheus-values.yaml
   
   # Deploy custom dashboards
   kubectl apply -f kubernetes/dashboards/
   ```

2. **Configure Ingress**
   ```bash
   kubectl apply -f kubernetes/ingress/monitoring-ingress.yaml
   ```

---

## Technology Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| **Prometheus** | 2.47+ | Metrics collection and storage |
| **Grafana** | 10.1+ | Metrics visualization and dashboards |
| **Elasticsearch** | 8.10+ | Log storage and search |
| **Kibana** | 8.10+ | Log visualization and analysis |
| **AlertManager** | 0.26+ | Alert routing and management |
| **Jaeger** | 1.49+ | Distributed tracing |

### Monitoring & Observability
| Technology | Purpose |
|------------|---------|
| **Prometheus** | Time-series metrics collection |
| **Node Exporter** | System metrics collection |
| **Blackbox Exporter** | Endpoint monitoring and health checks |
| **cAdvisor** | Container metrics collection |

### Logging & Analysis
| Technology | Purpose |
|------------|---------|
| **Filebeat** | Log shipping and forwarding |
| **Logstash** | Log processing and transformation |
| **Fluentd** | Log collection and aggregation |
| **Loki** | Log aggregation (alternative to ELK) |

### Alerting & Notification
| Technology | Purpose |
|------------|---------|
| **AlertManager** | Alert routing and silencing |
| **PagerDuty** | Incident management integration |
| **Slack** | Team notification integration |
| **Email SMTP** | Email alert delivery |

---

## Configuration

### Environment Variables

```env
# Environment Configuration
ENVIRONMENT=production
MONITORING_NAMESPACE=monitoring
CLUSTER_NAME=ghibli-food-cluster

# Prometheus Configuration
PROMETHEUS_PORT=9090
PROMETHEUS_RETENTION=30d
PROMETHEUS_STORAGE_SIZE=50Gi
PROMETHEUS_SCRAPE_INTERVAL=30s

# Grafana Configuration
GRAFANA_PORT=3000
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=secure_password
GRAFANA_PERSISTENCE_SIZE=10Gi

# Elasticsearch Configuration
ELASTICSEARCH_PORT=9200
ELASTICSEARCH_HEAP_SIZE=2g
ELASTICSEARCH_STORAGE_SIZE=100Gi
ELASTICSEARCH_REPLICAS=1

# Kibana Configuration
KIBANA_PORT=5601
KIBANA_ELASTICSEARCH_URL=http://elasticsearch:9200

# AlertManager Configuration
ALERTMANAGER_PORT=9093
ALERT_RETENTION=720h
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=alerts@yourdomain.com
SMTP_PASSWORD=app_password
ALERT_EMAIL_TO=admin@yourdomain.com

# Jaeger Configuration
JAEGER_COLLECTOR_PORT=14268
JAEGER_QUERY_PORT=16686
JAEGER_STORAGE=elasticsearch

# Service Endpoints for Monitoring
FRONTEND_URL=https://ghibli-food.com
BACKEND_API_URL=https://api.ghibli-food.com
ML_SERVICE_URL=https://ml.ghibli-food.com
DATABASE_ADMIN_URL=https://db.ghibli-food.com
```

### Prometheus Configuration
```yaml
# prometheus.yml
global:
  scrape_interval: 30s
  evaluation_interval: 30s
  external_labels:
    cluster: 'ghibli-food'
    environment: 'production'

rule_files:
  - "alert_rules/*.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093

scrape_configs:
  # Frontend monitoring
  - job_name: 'frontend'
    static_configs:
      - targets: ['frontend:3000']
    metrics_path: '/metrics'
    scrape_interval: 30s

  # Backend API monitoring
  - job_name: 'backend-api'
    static_configs:
      - targets: ['backend:5000']
    metrics_path: '/api/v1/metrics'
    scrape_interval: 15s

  # ML service monitoring
  - job_name: 'ml-service'
    static_configs:
      - targets: ['ml-service:8001']
    metrics_path: '/metrics'
    scrape_interval: 30s

  # Database monitoring
  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']
    scrape_interval: 30s

  # Redis monitoring
  - job_name: 'redis'
    static_configs:
      - targets: ['redis-exporter:9121']
    scrape_interval: 30s

  # Kubernetes monitoring
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
    - role: pod
    relabel_configs:
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
      action: keep
      regex: true
```

---

## Integration Examples

### Application Metrics Integration
```javascript
// Backend metrics integration
const promClient = require('prom-client')

// Create custom metrics
const httpRequestDuration = new promClient.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status']
})

const bookOperations = new promClient.Counter({
  name: 'book_operations_total',
  help: 'Total number of book operations',
  labelNames: ['operation', 'status']
})

const activeUsers = new promClient.Gauge({
  name: 'active_users_current',
  help: 'Current number of active users'
})

// Middleware for HTTP metrics
const metricsMiddleware = (req, res, next) => {
  const start = Date.now()
  
  res.on('finish', () => {
    const duration = (Date.now() - start) / 1000
    httpRequestDuration
      .labels(req.method, req.route?.path || req.path, res.statusCode)
      .observe(duration)
  })
  
  next()
}

// Business logic metrics
const trackBookOperation = (operation, success) => {
  bookOperations.labels(operation, success ? 'success' : 'error').inc()
}

// Expose metrics endpoint
app.get('/api/v1/metrics', (req, res) => {
  res.set('Content-Type', promClient.register.contentType)
  res.end(promClient.register.metrics())
})
```

### Custom Dashboard Configuration
```json
{
  "dashboard": {
    "title": "Ghibli Food Platform Overview",
    "tags": ["ghibli-food", "overview"],
    "timezone": "browser",
    "panels": [
      {
        "title": "API Response Time",
        "type": "stat",
        "targets": [
          {
            "expr": "rate(http_request_duration_seconds_sum[5m]) / rate(http_request_duration_seconds_count[5m])",
            "legendFormat": "{{route}}"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "s",
            "min": 0,
            "thresholds": {
              "steps": [
                {"color": "green", "value": null},
                {"color": "yellow", "value": 0.5},
                {"color": "red", "value": 1.0}
              ]
            }
          }
        }
      },
      {
        "title": "Active Users",
        "type": "graph",
        "targets": [
          {
            "expr": "active_users_current",
            "legendFormat": "Active Users"
          }
        ],
        "yAxes": [
          {
            "min": 0,
            "unit": "short"
          }
        ]
      },
      {
        "title": "Book Operations Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(book_operations_total[5m])",
            "legendFormat": "{{operation}}"
          }
        ]
      }
    ]
  }
}
```

### Alert Rules Configuration
```yaml
# alert_rules.yml
groups:
  - name: ghibli_food_alerts
    rules:
    - alert: HighErrorRate
      expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.1
      for: 5m
      labels:
        severity: critical
        service: "{{ $labels.job }}"
      annotations:
        summary: "High error rate detected on {{ $labels.job }}"
        description: "Error rate is {{ $value | humanizePercentage }} for the last 5 minutes"

    - alert: DatabaseConnectionsHigh
      expr: pg_stat_database_numbackends > 80
      for: 2m
      labels:
        severity: warning
        service: database
      annotations:
        summary: "High database connection count"
        description: "PostgreSQL has {{ $value }} active connections"

    - alert: MLServiceDown
      expr: up{job="ml-service"} == 0
      for: 1m
      labels:
        severity: critical
        service: ml-service
      annotations:
        summary: "ML Service is down"
        description: "The ML recommendation service is not responding"

    - alert: DiskSpaceWarning
      expr: (node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100 < 10
      for: 5m
      labels:
        severity: warning
        service: infrastructure
      annotations:
        summary: "Disk space running low"
        description: "Disk space is below 10% on {{ $labels.instance }}"

    - alert: HighMemoryUsage
      expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 90
      for: 5m
      labels:
        severity: critical
        service: infrastructure
      annotations:
        summary: "High memory usage"
        description: "Memory usage is above 90% on {{ $labels.instance }}"
```

### Distributed Tracing Integration
```javascript
// Jaeger tracing integration
const opentracing = require('opentracing')
const jaeger = require('jaeger-client')

// Initialize tracer
const config = {
  serviceName: 'ghibli-food-api',
  sampler: {
    type: 'const',
    param: 1,
  },
  reporter: {
    logSpans: true,
    agentHost: process.env.JAEGER_AGENT_HOST || 'localhost',
    agentPort: process.env.JAEGER_AGENT_PORT || 6832,
  },
}

const tracer = jaeger.initTracer(config)
opentracing.initGlobalTracer(tracer)

// Tracing middleware
const tracingMiddleware = (req, res, next) => {
  const parentSpan = tracer.extract(opentracing.FORMAT_HTTP_HEADERS, req.headers)
  const span = tracer.startSpan(`${req.method} ${req.path}`, {
    childOf: parentSpan,
    tags: {
      [opentracing.Tags.HTTP_METHOD]: req.method,
      [opentracing.Tags.HTTP_URL]: req.url,
      [opentracing.Tags.SPAN_KIND]: opentracing.Tags.SPAN_KIND_RPC_SERVER,
    }
  })

  req.span = span
  
  res.on('finish', () => {
    span.setTag(opentracing.Tags.HTTP_STATUS_CODE, res.statusCode)
    if (res.statusCode >= 400) {
      span.setTag(opentracing.Tags.ERROR, true)
    }
    span.finish()
  })
  
  next()
}

// Custom span creation
const trackRecommendation = async (userId, bookId) => {
  const span = tracer.startSpan('generate_recommendation')
  span.setTag('user.id', userId)
  span.setTag('book.id', bookId)
  
  try {
    const recommendation = await mlService.getRecommendations(userId)
    span.setTag('recommendations.count', recommendation.length)
    return recommendation
  } catch (error) {
    span.setTag(opentracing.Tags.ERROR, true)
    span.log({ error: error.message })
    throw error
  } finally {
    span.finish()
  }
}
```

---

## Development

### Development Scripts
```bash
# Local development
docker-compose up -d              # Start monitoring stack
docker-compose logs -f            # Follow logs
docker-compose down               # Stop services

# Configuration management
./scripts/update-dashboards.sh    # Update Grafana dashboards
./scripts/validate-alerts.sh      # Validate alert rules
./scripts/backup-config.sh        # Backup monitoring configuration

# Testing
./scripts/test-alerts.sh          # Test alert firing
./scripts/load-test.sh            # Generate test load
./scripts/health-check.sh         # Verify all services

# Maintenance
./scripts/cleanup-old-logs.sh     # Clean up old log data
./scripts/optimize-indices.sh     # Optimize Elasticsearch indices
./scripts/update-retention.sh     # Update data retention policies
```

### Monitoring Best Practices
- **SLI/SLO Definition**: Define clear Service Level Indicators and Objectives
- **Alert Fatigue Prevention**: Implement alert severity levels and escalation
- **Dashboard Organization**: Group related metrics and use consistent naming
- **Data Retention**: Balance storage costs with historical analysis needs
- **Performance Impact**: Monitor the monitoring system's resource usage

### Custom Metrics Development
```python
# Python custom metrics example
from prometheus_client import Counter, Histogram, Gauge, start_http_server
import time

# Define custom metrics
recommendation_requests = Counter('ml_recommendation_requests_total', 'Total recommendation requests', ['user_type', 'algorithm'])
recommendation_latency = Histogram('ml_recommendation_duration_seconds', 'Time spent generating recommendations')
model_accuracy = Gauge('ml_model_accuracy_score', 'Current model accuracy score')

# Instrument code
@recommendation_latency.time()
def generate_recommendations(user_id, algorithm='hybrid'):
    recommendation_requests.labels(user_type='registered', algorithm=algorithm).inc()
    
    # Your recommendation logic here
    time.sleep(0.1)  # Simulate processing
    
    return recommendations

# Update model accuracy periodically
def update_model_metrics():
    accuracy = calculate_model_accuracy()
    model_accuracy.set(accuracy)

# Start metrics server
start_http_server(8002)
```

---

## Contributing

1. **Monitoring Standards**
   - Follow Prometheus naming conventions for metrics
   - Use consistent labeling strategies across services
   - Implement proper alert thresholds based on SLAs
   - Document all custom metrics and their business purpose

2. **Dashboard Guidelines**
   - Create dashboards that tell a story about system health
   - Use appropriate visualization types for different metric types
   - Implement consistent color schemes and naming conventions
   - Include documentation panels explaining dashboard purpose

3. **Alert Management**
   - Define clear alert severity levels (critical, warning, info)
   - Implement proper alert routing and escalation policies
   - Include runbook links in alert descriptions
   - Test alert conditions before deploying to production

4. **Performance Considerations**
   - Monitor the impact of monitoring on application performance
   - Implement efficient metric collection to minimize overhead
   - Use appropriate scrape intervals for different metric types
   - Regularly review and optimize query performance

---

**Part of the Ghibli Food Recipe Platform Ecosystem** 🍜✨