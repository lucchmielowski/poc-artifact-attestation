# POC Artifact Attestation

A proof-of-concept Go application demonstrating secure Docker image building, signing, and attestation using GitHub Actions.

## Features

- **Go Web Server**: Simple HTTP server with health check endpoint
- **Multi-architecture Docker Image**: Supports linux/amd64 and linux/arm64
- **Security Best Practices**: Non-root user, minimal base image, health checks
- **GitHub Actions CI/CD**: Automated testing, building, and deployment
- **Image Attestation**: Build provenance and SBOM attestation
- **Image Signing**: Sigstore/cosign integration
- **Security Scanning**: Trivy vulnerability scanning and policy checks

## Quick Start

### Local Development

```bash
# Run the application locally
go run main.go

# Test endpoints
curl http://localhost:8080/
curl http://localhost:8080/health
```

### Docker Build

```bash
# Build the image
docker build -t go-test-app .

# Run the container
docker run -p 8080:8080 go-test-app
```

## GitHub Actions Workflows

### 1. CI Workflow (`.github/workflows/ci.yml`)
- **Triggers**: Push to main/develop, Pull Requests
- **Features**:
  - Go testing and linting
  - Docker image building (multi-arch)
  - Image pushing to GHCR (non-PR builds)
  - Build provenance and SBOM generation

### 2. Release Workflow (`.github/workflows/release.yml`)
- **Triggers**: Git tags (v*), Manual dispatch
- **Features**:
  - Multi-architecture image building
  - Image signing with Sigstore/cosign
  - Build provenance attestation
  - SBOM attestation
  - Automatic GitHub release creation

### 3. Security Workflow (`.github/workflows/security.yml`)
- **Triggers**: Push to main/develop, Pull Requests, Weekly schedule
- **Features**:
  - Trivy vulnerability scanning
  - OPA policy checks
  - Checkov infrastructure scanning
  - SARIF result uploads

## Image Attestation

This project demonstrates the use of GitHub's attestation actions:

- **`actions/attest-build-provenance@v2`**: Creates build provenance attestations
- **`actions/attest-sbom@v2`**: Creates SBOM attestations

### Verification

```bash
# Verify image signature
cosign verify ghcr.io/${{ github.repository }}@${{ digest }}

# Verify build provenance attestation
cosign verify-attestation --type buildprovenance ghcr.io/${{ github.repository }}@${{ digest }}

# Verify SBOM attestation
cosign verify-attestation --type sbom ghcr.io/${{ github.repository }}@${{ digest }}
```

## Security Features

### Dockerfile Security
- Non-root user execution
- Minimal Alpine Linux base
- Health check instructions
- Multi-stage build optimization
- Proper layer caching

### Policy Enforcement
- OPA policies for Dockerfile compliance
- Automated security scanning
- Vulnerability assessment
- Infrastructure as Code validation

## Repository Structure

```
.
├── .github/
│   ├── workflows/
│   │   ├── ci.yml              # Continuous Integration
│   │   ├── release.yml         # Release and Attestation
│   │   └── security.yml        # Security Scanning
│   └── dependabot.yml          # Dependency Updates
├── policies/
│   └── dockerfile.rego         # OPA Security Policies
├── main.go                     # Go Application
├── go.mod                      # Go Module
├── Dockerfile                  # Multi-stage Docker Build
├── .dockerignore               # Docker Build Context
└── README.md                   # This File
```

## Prerequisites

- Go 1.21+
- Docker with Buildx support
- GitHub repository with Actions enabled
- GitHub Container Registry access

## Configuration

### Environment Variables
- `PORT`: Server port (default: 8080)
- `REGISTRY`: Container registry (default: ghcr.io)
- `IMAGE_NAME`: Image name (default: repository name)

### Secrets
- `GITHUB_TOKEN`: Automatically provided by GitHub Actions

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Ensure all workflows pass
5. Submit a pull request

## License

This project is licensed under the MIT License.

