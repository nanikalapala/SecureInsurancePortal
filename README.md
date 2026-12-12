# Secure Insurance Portal

> A full-stack insurance administration project with an automated DevSecOps pipeline, Docker containerization, AWS security reporting, and EC2 deployment.

[![CI/CD Pipeline](https://github.com/nanikalapala/SecureInsurancePortal/actions/workflows/pipeline.yml/badge.svg)](https://github.com/nanikalapala/SecureInsurancePortal/actions/workflows/pipeline.yml)
[![Node.js](https://img.shields.io/badge/Node.js-24-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![AWS](https://img.shields.io/badge/AWS-OIDC%20%7C%20S3%20%7C%20SSM-FF9900?logo=amazonwebservices&logoColor=white)](https://aws.amazon.com/)

**Secure Insurance Portal** is an end-to-end portfolio project that combines a Node.js/Express insurance admin dashboard with MySQL, Docker, GitHub Actions, DevSecOps tooling, AWS, and EC2 deployment.

The project demonstrates the complete software delivery lifecycle: application development, dependency installation, syntax and code-quality checks, source and dependency scanning, container image creation and scanning, secure deployment, dynamic security testing, and AI-assisted security reporting.

## What This Project Demonstrates

- Building a role-based insurance administration interface with Node.js and EJS
- Designing REST-style APIs backed by a relational MySQL database
- Packaging and running applications consistently with Docker
- Automating validation and deployment with GitHub Actions
- Applying shift-left and supply-chain security practices
- Publishing immutable container images to Docker Hub
- Deploying to EC2 through SSH
- Using GitHub OIDC to assume a short-lived AWS role
- Sanitizing security findings before sending them to cloud processing
- Producing and archiving security reports as workflow artifacts

## Project Architecture

```mermaid
flowchart LR
    A[Developer] -->|Push or Pull Request| B[GitHub Repository]
    B --> C[GitHub Actions CI/CD]
    C --> D[Install and Test]
    D --> E[SonarQube, Semgrep, Snyk, Trivy]
    E -->|Master/Main| F[Build Docker Image]
    F --> G[Scan Container]
    G --> H[Push to Docker Hub]
    H --> I[Deploy through SSH]
    I --> J[Ubuntu EC2]
    J --> K[Insurance Container on Port 3001]
    K --> L[OWASP ZAP DAST Scan]
    K --> M[MySQL Database]

    C --> N[AI Security Report Workflow]
    N --> O[Trivy and Gitleaks]
    O --> P[Sanitize Findings]
    P -->|OIDC| Q[AWS S3]
    Q --> R[EC2 Systems Manager]
    R --> S[Markdown Security Report]
```

## Project Overview

This repository demonstrates:

- A containerized web application
- Automated CI/CD with GitHub Actions
- Static, dependency, container, secret, and DAST security checks
- SonarQube code quality analysis
- Docker image publishing to Docker Hub
- Deployment to an Ubuntu EC2 instance over SSH
- A report-only AI security workflow using AWS OIDC, S3, and Systems Manager
- CSRF protection for browser form submissions
- PDF and Excel report generation

## Application Features

| Area | Supported operations |
| --- | --- |
| Authentication | Login, login failure page, signup, and password change views |
| Dashboard | Policy, claim, and customer metrics |
| Policies | View, add, update, and delete policy records |
| Members | View and manage member records |
| Claims | View and manage insurance claims |
| Payments | View and manage payment records |
| Users | Administrative user view |
| Notifications | Notification page |
| Reports | Web report views and Excel/PDF downloads |

## Technology Stack

- **Frontend:** HTML, CSS, JavaScript, EJS
- **Backend:** Node.js and Express
- **Database:** MySQL
- **Database driver:** mysql2
- **Security middleware:** cookie-parser and csurf
- **Reports:** PDFKit and ExcelJS
- **Containerization:** Docker and Alpine Linux
- **CI/CD:** GitHub Actions
- **Code quality:** SonarQube
- **Security:** Semgrep, Snyk, Trivy, Gitleaks, and OWASP ZAP
- **Cloud/reporting:** AWS IAM OIDC, S3, EC2, and Systems Manager

## Repository Layout

```text
.github/workflows/       GitHub Actions CI/CD and AI security workflows
public/                  Static HTML, CSS, and browser JavaScript
views/                   Server-rendered EJS views
database/                Database dump
scripts/                 Security report processing utilities
test/                    Node.js tests
server.js                Express application and API routes
db.js                    MySQL connection configuration
Dockerfile               Production container definition
insurance.sql            Database schema and seed data
sonar-project.properties SonarQube project configuration
```

## Prerequisites

Install the following for local development:

- Node.js 24 or a compatible supported Node.js release
- npm
- MySQL 8 or a compatible MySQL server
- Docker, for containerized execution
- A GitHub account for Actions workflows
- Docker Hub credentials for image publishing
- An Ubuntu EC2 host for deployment

## Local Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/nanikalapala/SecureInsurancePortal.git
   cd SecureInsurancePortal
   ```

2. Install dependencies:

   ```bash
   npm ci
   ```

3. Create the MySQL database and schema:

   ```bash
   mysql -u root -p < insurance.sql
   ```

   To restore the full dump instead:

   ```bash
   mysql -u root -p < database/insurance_db_dump.sql
   ```

4. Start the application:

   ```bash
   npm start
   ```

5. Open `http://localhost:3000`.

The application currently listens on port `3000`. Its database configuration uses the Docker host gateway `172.17.0.1`, so running MySQL on a different host or port may require updating `db.js`.

## Database Configuration

The default schema creates the `insurance_db` database and these tables:

- `users`
- `members`
- `policies`
- `claims`
- `payments`

The database connection is configured in `db.js`. Database and application credentials must be replaced with environment-backed secrets before a real deployment. Do not commit production passwords or API tokens.

## Docker

Build the image locally:

```bash
docker build -t insurance-portal:latest .
```

Run the application:

```bash
docker run -d \
  --name insurance-app \
  --restart unless-stopped \
  -p 3001:3000 \
  -e NODE_ENV=production \
  insurance-portal:latest
```

Open `http://localhost:3001`.

The container runs as a non-root user and declares port `3000`. The Dockerfile also adds a health check for `/health`; the application should expose that route for the health check to pass.

## CI/CD Pipeline

The main workflow is `.github/workflows/pipeline.yml`.

### Triggers

- Pushes to `master`, `main`, or `develop`
- Pull requests targeting `master` or `main`
- Manual `workflow_dispatch`

### Quality and Security Stage

For every trigger, the pipeline:

1. Checks out the repository.
2. Configures Node.js 24.
3. Installs dependencies with `npm ci`.
4. Checks `server.js` JavaScript syntax.
5. Runs a SonarQube scan.
6. Runs Semgrep.
7. Runs a Snyk dependency test.
8. Runs a Trivy filesystem scan for high and critical findings.

### Build and Push Stage

For pushes to `master` or `main`, the pipeline:

1. Sets up Docker Buildx.
2. Logs in to Docker Hub.
3. Builds `DOCKER_USERNAME/insurance-portal:latest`.
4. Scans the image with Snyk.
5. Scans the image with Trivy.
6. Pushes the image to Docker Hub.

### EC2 Deployment Stage

After a successful build and push, the workflow connects to EC2 with SSH and:

1. Pulls the latest image.
2. Stops and removes the existing `insurance-app` container.
3. Removes unused Docker images.
4. Starts the new container on host port `3001`.
5. Restarts it automatically unless explicitly stopped.

### DAST Stage

After deployment, OWASP ZAP performs a baseline scan against the EC2 host. ZAP findings are collected as workflow artifacts and do not currently fail the job.

## GitHub Actions Secrets

Configure the following repository or environment secrets before running the pipeline:

| Secret | Purpose |
| --- | --- |
| `SONAR_HOST_URL` | SonarQube server URL |
| `SONAR_TOKEN` | SonarQube authentication token |
| `SEMGREP_APP_TOKEN` | Semgrep App authentication |
| `SNYK_TOKEN` | Snyk authentication |
| `DOCKER_USERNAME` | Docker Hub account or organization |
| `DOCKER_PASSWORD` | Docker Hub password or access token |
| `EC2_HOST` | Public EC2 hostname or IP address |
| `EC2_SSH_KEY` | Private SSH key used to deploy to EC2 |

Use repository environment protection rules for production deployment where appropriate.

## AI Security Report Workflow

`.github/workflows/ai-security-report.yml` is a report-only workflow that runs manually on `master`.

It:

1. Runs Trivy and Gitleaks.
2. Sanitizes findings into approved JSON fields.
3. Authenticates to AWS with GitHub OIDC.
4. Uploads sanitized findings to S3.
5. Invokes an EC2 Systems Manager document.
6. Downloads the generated Markdown report.
7. Publishes the report as a GitHub Actions artifact.
8. Deletes local raw scanner files.

The AWS role, S3 bucket, EC2 instance, and SSM document values are configured in the workflow. Use an AWS trust policy that limits the role to the repository and required refs.

## Testing

Run the test command:

```bash
npm test
```

The current test suite is under `test/`, and additional integration and route tests should cover login, database operations, exports, and container startup.

## Recommended Production Improvements

- Move MySQL credentials and all deployment credentials into environment variables or a secrets manager.
- Remove hard-coded passwords and scanner tokens from source files.
- Add password hashing and a secure session strategy.
- Add a `/health` endpoint and a database readiness check.
- Run migrations or an initialization process before application startup.
- Add real unit, integration, and end-to-end tests.
- Use image tags derived from Git commit SHAs instead of only `latest`.
- Configure Trivy, Snyk, Sonar, Semgrep, and ZAP failure policies deliberately.
- Add HTTPS with a reverse proxy or load balancer.
- Enforce branch protection and required status checks.
- Add database backups and a rollback procedure.
- Restrict the EC2 security group to required ports and trusted networks.

## Author

- Portfolio: https://portfolio-puce-five-36.vercel.app
- LinkedIn: https://www.linkedin.com/in/brahma-teja-kalapala-b96aa424a
- GitHub: https://github.com/nanikalapala
