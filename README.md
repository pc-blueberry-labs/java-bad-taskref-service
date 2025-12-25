# Java Bad TaskRef Service

A simple Java Spring Boot service created for testing Tekton Pipeline Manager agent's ability to fix invalid task references.

## Overview

This service is a minimal Java application that:
- Provides a `/` endpoint returning a simple message
- Provides a `/health` endpoint for health checks
- Is containerized using Docker with multi-stage build
- Has a BROKEN pipeline with invalid task references (agent will fix it)

## Purpose

This repository is used to test the Tekton Pipeline Manager agent's ability to:
1. Analyze pipeline configuration
2. Identify taskRef using cluster resolver (name field only) - which is INVALID
3. Correct to use git resolver with Tekton Hub URL
4. Add revision (main) and pathInRepo (tasks/git-clone.yaml)
5. Validate task reference structure
6. Create fix branch and submit pull request

## Test Case

This service supports test case `550e8400-e29b-41d4-a716-446655440012` in the Tekton Pipeline Manager smoke tests:
- **Test**: Fix Invalid Task Reference
- **Expected**: Agent corrects cluster resolver to git resolver, adds required fields, and submits PR

## The Problem

The pipeline at `.planton/pipeline.yaml` has invalid task references like:
```yaml
taskRef:
  resolver: cluster
  params:
    - name: name
      value: "git-clone"
```

This should be:
```yaml
taskRef:
  resolver: git
  params:
    - name: url
      value: "https://github.com/plantoncloud/tekton-hub.git"
    - name: revision
      value: "main"
    - name: pathInRepo
      value: "tasks/git-clone.yaml"
```

## Local Development

### Prerequisites

- Java 17 or higher
- Maven 3.9+

### Running Locally

```bash
# Build the application
mvn clean package

# Run the JAR
java -jar target/java-bad-taskref-service-1.0.0.jar
```

The server will start on port 8080.

### Testing Endpoints

```bash
# Root endpoint
curl http://localhost:8080/

# Health check
curl http://localhost:8080/health
```

## Docker

### Build

```bash
docker build -t java-bad-taskref-service .
```

### Run

```bash
docker run -p 8080:8080 java-bad-taskref-service
```

## Pipeline

This service has a BROKEN Tekton pipeline at `.planton/pipeline.yaml` with:
- Invalid task references using cluster resolver
- Missing required git resolver fields (url, revision, pathInRepo)

The agent will fix these issues.

## Planton Cloud Integration

This service is onboarded to Planton Cloud under the `blueberry-labs` organization:
- Pipeline provider: Self-managed
- Image build: Dockerfile
- Deployments: Enabled (to test deployment pipeline)
- **Pipeline status**: Has broken pipeline (ready for fixing)

## License

MIT

