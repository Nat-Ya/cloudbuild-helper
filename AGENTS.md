# CloudBuild Helper - Agent Development Guidelines

This document provides guidelines for AI agents and developers working on the CloudBuild Helper project.

## Project Overview

CloudBuild Helper is an npm package that optimizes cloud build costs by monitoring usage and intelligently routing builds based on configurable thresholds. See [docs/INITIAL_SPEC.md](docs/INITIAL_SPEC.md) for detailed specifications.

## Repository Structure

```
cloudbuild-helper/
├── docs/                    # Documentation files
│   └── INITIAL_SPEC.md      # Initial project specifications
├── src/                     # Source code (to be created)
│   ├── index.ts             # Main entry point
│   ├── providers/           # Cloud provider integrations
│   │   ├── google.ts        # Google Cloud Build
│   │   ├── azure.ts         # Azure DevOps
│   │   └── aws.ts           # AWS CodeBuild
│   ├── core/                # Core functionality
│   │   ├── cost-tracker.ts  # Cost tracking logic
│   │   ├── threshold.ts     # Threshold evaluation
│   │   └── config.ts        # Configuration management
│   └── utils/               # Utility functions
├── test/                    # Test files
├── .gitignore               # Git ignore rules
├── LICENSE                  # MIT License
├── README.md                # Project readme
├── AGENTS.md                # This file
└── package.json             # npm package configuration (to be created)
```

## Development Guidelines

### Code Style

- **Language**: TypeScript
- **Module System**: ES Modules with CommonJS compatibility
- **Formatting**: Use Prettier with default settings
- **Linting**: ESLint with TypeScript recommended rules
- **Testing**: Jest or Vitest for unit and integration tests

### Commit Conventions

Follow conventional commits format:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

### Pull Request Process

1. Create feature branch from `main`
2. Implement changes with tests
3. Ensure all tests pass
4. Update documentation if needed
5. Request review

## Key Implementation Notes

### Provider Integration Priority

1. **Google Cloud Build** (Phase 1)
   - Use Cloud Billing API for cost data
   - Use Cloud Build API for build metrics
   - Handle authentication via service account or ADC

2. **Azure DevOps** (Phase 2)
   - Azure Cost Management API
   - Azure DevOps REST API for pipeline data

3. **AWS CodeBuild** (Phase 2)
   - AWS Cost Explorer API
   - CodeBuild API for build information

### Core Algorithms

#### Cost Evaluation

```typescript
async function evaluate(config: Config): Promise<EvaluationResult> {
  const currentCost = await getCurrentMonthlyCost(config.provider);
  const currentUsage = await getCurrentUsage(config.provider);
  
  // Handle free tier mode (threshold = 0)
  if (config.threshold === 0) {
    const withinFreeTier = isWithinFreeTier(config.provider, currentUsage);
    return {
      shouldUseCloud: withinFreeTier,
      currentCost,
      remainingBudget: 0,
      recommendation: withinFreeTier 
        ? 'Using free tier' 
        : 'Free tier exhausted, use alternative'
    };
  }
  
  // Standard threshold evaluation with margin
  const marginCost = calculateMarginCost(config.margin);
  const effectiveThreshold = config.threshold - marginCost;
  
  return {
    shouldUseCloud: currentCost < effectiveThreshold,
    currentCost,
    remainingBudget: Math.max(0, effectiveThreshold - currentCost),
    recommendation: generateRecommendation(currentCost, effectiveThreshold)
  };
}
```

#### Free Tier Detection

```typescript
function isWithinFreeTier(provider: Provider, usage: Usage): boolean {
  const freeTierLimits = getFreeTierLimits(provider);
  
  // Safety check: if limits unavailable, default to not using cloud
  if (!freeTierLimits || freeTierLimits.minutes == null) {
    console.warn(`Free tier limits unavailable for ${provider}`);
    return false;
  }
  
  return usage.buildMinutes <= freeTierLimits.minutes;
}
```

### Error Handling

- Gracefully handle API rate limits
- Provide meaningful error messages
- Implement retry logic with exponential backoff
- Default to safe behavior (local build) on errors

### Security Considerations

- Never log credentials or sensitive data
- Support credential rotation
- Validate all external inputs
- Use secure credential storage (environment variables, secret managers)

## Testing Requirements

### Unit Tests

- Test each provider integration independently
- Mock external API calls
- Cover edge cases (zero threshold, negative values, API failures)

### Integration Tests

- Test with real cloud provider APIs (optional, requires credentials)
- Verify end-to-end cost evaluation flow

### Test Coverage Target

Aim for >80% code coverage on core functionality.

## Documentation Standards

- All public APIs must have JSDoc comments
- Include usage examples in README
- Keep CHANGELOG.md updated
- Document breaking changes prominently

## Build and Release

### Build Commands

```bash
# Install dependencies
npm install

# Build TypeScript
npm run build

# Run tests
npm test

# Lint code
npm run lint

# Publish to npm
npm publish
```

### Versioning

Follow semantic versioning (SemVer):
- MAJOR: Breaking changes
- MINOR: New features (backward compatible)
- PATCH: Bug fixes

## Getting Help

- Review existing documentation in `/docs`
- Check GitHub Issues for known problems
- Reference the initial specification for project requirements

## Quick Start for Agents

1. Read `docs/INITIAL_SPEC.md` to understand project requirements
2. Check existing code structure before making changes
3. Run existing tests before modifying code
4. Follow the established patterns in the codebase
5. Document any new features or changes
6. Test thoroughly before submitting changes
