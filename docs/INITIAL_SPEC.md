# CloudBuild Helper - Initial Specification

## Overview

CloudBuild Helper is an npm package designed to optimize cloud build costs by intelligently managing build execution across multiple cloud providers. It helps developers and teams make cost-effective decisions about where to run their builds based on real-time cost analysis and configurable thresholds.

## Core Objectives

### 1. Cloud Build Cost Monitoring

Query and retrieve current cloud build costs from major cloud providers:

- **Phase 1**: Google Cloud Build (GCP)
- **Phase 2**: Extend support to additional providers:
  - Microsoft Azure DevOps / Azure Pipelines
  - Amazon Web Services (AWS CodeBuild)

### 2. Cost-Based Build Routing

Implement intelligent build routing based on cost thresholds:

| Scenario | Behavior |
|----------|----------|
| Monthly cost < threshold | Execute build in cloud |
| Monthly cost ≥ threshold | Route to alternative (local runner, self-hosted, etc.) |
| Threshold = 0 | Use cloud build only within free tier limits |

### 3. Free Tier Optimization

When `threshold=0`, the system will:

- Track free tier usage for the current billing period
- Automatically trigger cloud builds until free tier quota is exhausted
- Seamlessly switch to alternative build methods once free tier is depleted

### 4. Time Margin Configuration

Accept a configurable margin (in minutes) to:

- Account for build duration uncertainty
- Prevent unexpected cost overruns
- Allow buffer time for cost calculation latency

## Technical Requirements

### Cloud Cost Management API Integration

Research and integrate with cost management APIs:

- **Google Cloud**: Cloud Billing API, Cloud Build API
- **Azure**: Cost Management API, Azure DevOps REST API
- **AWS**: Cost Explorer API, CodeBuild API

### Package Distribution

- Publish as a public npm package
- Support both CommonJS and ES Modules
- Provide TypeScript type definitions

## Future Capabilities to Explore

1. **Multi-Provider Cost Comparison**: Compare build costs across providers in real-time
2. **Cost Forecasting**: Predict end-of-month costs based on current usage patterns
3. **Build Queue Management**: Queue builds during off-peak hours for cost savings
4. **Notification System**: Alert when approaching cost thresholds
5. **Historical Cost Analytics**: Track and visualize build cost trends over time
6. **GitHub Actions Integration**: Direct integration with GitHub Actions workflows
7. **CI/CD Pipeline Plugins**: Native plugins for popular CI/CD platforms
8. **Cost Allocation Tags**: Support for cost center and project-based tracking
9. **Budget Alerts**: Configurable alerts for budget milestones
10. **Build Optimization Suggestions**: AI-powered recommendations for cost reduction

## Configuration Example

### ES Modules (Recommended)

```javascript
import { CloudBuildHelper } from 'cloudbuild-helper';

const config = {
  provider: 'google',           // 'google' | 'azure' | 'aws'
  threshold: 50.00,             // Monthly cost threshold in USD (0 for free tier only)
  margin: 15,                   // Buffer time in minutes
  fallbackStrategy: 'local',    // 'local' | 'self-hosted' | 'skip'
  credentials: {
    // Provider-specific credentials
  }
};

const helper = new CloudBuildHelper(config);

// Check if cloud build should be used
const { shouldUseCloud, currentCost, remainingBudget } = await helper.evaluate();
```

### CommonJS

```javascript
const { CloudBuildHelper } = require('cloudbuild-helper');

const config = {
  provider: 'google',
  threshold: 50.00,
  margin: 15,
  fallbackStrategy: 'local',
  credentials: {}
};

const helper = new CloudBuildHelper(config);
const result = await helper.evaluate();
```

## Success Criteria

- [ ] Accurate cost retrieval from Google Cloud Build
- [ ] Reliable threshold-based decision making
- [ ] Free tier tracking and automatic switching
- [ ] Margin calculation working correctly
- [ ] Well-documented API
- [ ] Comprehensive test coverage
- [ ] Published to npm registry
