# Bob Build Spec: Legacy-to-Microservice Factory POC

## 0. Purpose
Build a proof-of-concept demo application called **Legacy-to-Microservice Factory**.

This is for a hackathon demo using **IBM Bob** as the AI-powered development partner.

The POC should show how a user can paste messy legacy business logic or a plain-English legacy workflow into a frontend, click one button, and watch IBM Bob produce a modern microservice package.

The demo does **not** need to be production-grade. It must be convincing, polished, and end-to-end enough for judges to understand the value.

---

## 1. One-line product pitch
Paste old backend logic in. IBM Bob analyzes it, extracts the business capability, and generates a tested, documented, Dockerized microservice.

---

## 2. Demo scenario
Use one fixed demo scenario for the POC:

**Legacy inventory modernization**

The user pastes this sample legacy workflow:

```text
Legacy Inventory Module

The current inventory logic is buried inside a large monolith. It manages products, SKUs, available stock, reserved stock, reorder thresholds, suppliers, and low-stock alerts.

Business rules:
- Products have name, SKU, description, price, supplier, and warehouse location.
- Available quantity cannot go below zero.
- A reservation reduces available quantity and increases reserved quantity.
- A reservation expires after 30 minutes if not confirmed.
- If available quantity drops below the reorder threshold, the system should create a low-stock alert.
- Managers need endpoints to create, update, delete, and search products.
- Warehouse staff need endpoints to reserve stock, release stock, and confirm stock movement.
- All API calls should be logged for audit purposes.
- The new service should expose REST APIs, use PostgreSQL, include tests, include OpenAPI docs, and run with Docker Compose.
```

---

## 3. What the POC must demonstrate
The app must demonstrate this flow:

1. User enters legacy workflow text in the frontend.
2. User clicks **Modernize with Bob**.
3. Frontend shows a live multi-step Bob pipeline.
4. Backend orchestrates the generation process.
5. Bob produces analysis, API design, generated service files, tests, docs, and packaging artifacts.
6. Frontend displays final outputs and demo metrics.

For demo purposes, it is acceptable to use deterministic sample generated files if direct IBM Bob API automation is limited. However, the UI and backend should be structured as if Bob is performing each stage.

---

## 4. Required frontend
Create a React + TypeScript frontend.

Preferred styling:
- Use IBM Carbon Design components if available.
- If Carbon setup is too slow, use clean custom CSS with IBM-like spacing, cards, progress indicators, and neutral colors.

### Frontend pages/components

#### 4.1 Main page
Title:

```text
Legacy-to-Microservice Factory
```

Subtitle:

```text
Use IBM Bob to transform legacy business logic into a deployable microservice.
```

Main layout:
- Left panel: legacy input
- Right panel: Bob pipeline status
- Bottom panel: generated output summary

#### 4.2 Legacy input panel
Fields:
- Project name input, default: `inventory-service`
- Legacy workflow textarea prefilled with the demo inventory workflow
- Target language dropdown with options:
  - Go
  - Node.js
- Database dropdown:
  - PostgreSQL
- Checkbox options:
  - Generate tests
  - Generate Docker files
  - Generate OpenAPI spec
  - Generate runbook

Primary button:

```text
Modernize with Bob
```

#### 4.3 Bob pipeline panel
Show these stages as cards or timeline steps:

1. **Analyze Legacy Logic**
2. **Identify Service Boundary**
3. **Design API + Data Model**
4. **Generate Microservice Code**
5. **Generate Tests**
6. **Package with Docker**
7. **Generate Documentation**
8. **Create Transformation Report**

Each stage should show one of these statuses:
- Waiting
- Running
- Complete
- Failed

During demo, animate stages sequentially.

#### 4.4 Live log panel
Show streaming-style log messages such as:

```text
[Bob] Reading legacy workflow...
[Bob] Identified Product, InventoryItem, Reservation, Supplier, LowStockAlert entities.
[Bob] Detected 6 core business rules.
[Bob] Designing REST API surface...
[Bob] Generated 14 endpoints.
[Bob] Creating PostgreSQL schema...
[Bob] Writing service layer and handlers...
[Bob] Generating unit tests...
[Bob] Test coverage target reached: 84%.
[Bob] Creating Dockerfile and docker-compose.yml...
[Bob] Writing OpenAPI specification...
[Bob] Transformation complete.
```

#### 4.5 Output summary panel
After generation completes, show metrics:

- Generated endpoints: `14`
- Generated files: `32`
- Test coverage: `84%`
- Dockerized: `Yes`
- OpenAPI generated: `Yes`
- Estimated manual effort: `2 weeks`
- Bob-assisted demo time: `Under 45 minutes`

Show buttons:
- View Service Boundary
- View API Design
- View OpenAPI Spec
- View Test Report
- View Runbook
- View Transformation Report
- Download Generated Package

---

## 5. Required backend
Create a simple backend API.

Preferred stack:
- Node.js + Express, or Go if faster.
- The frontend should call this backend.

### Backend endpoints

#### `POST /api/modernize`
Starts a modernization job.

Request body:

```json
{
  "projectName": "inventory-service",
  "legacyInput": "legacy workflow text",
  "targetLanguage": "go",
  "database": "postgresql",
  "generateTests": true,
  "generateDocker": true,
  "generateOpenAPI": true,
  "generateRunbook": true
}
```

Response:

```json
{
  "jobId": "demo-job-001",
  "status": "started"
}
```

#### `GET /api/jobs/:jobId/status`
Returns job progress.

Response:

```json
{
  "jobId": "demo-job-001",
  "status": "running",
  "currentStage": "Generate Tests",
  "progress": 62,
  "logs": [
    "[Bob] Reading legacy workflow...",
    "[Bob] Designing REST API surface..."
  ],
  "stages": [
    { "name": "Analyze Legacy Logic", "status": "complete" },
    { "name": "Identify Service Boundary", "status": "complete" },
    { "name": "Design API + Data Model", "status": "complete" },
    { "name": "Generate Microservice Code", "status": "complete" },
    { "name": "Generate Tests", "status": "running" }
  ]
}
```

#### `GET /api/jobs/:jobId/outputs`
Returns generated artifact summaries.

Response:

```json
{
  "jobId": "demo-job-001",
  "metrics": {
    "endpoints": 14,
    "generatedFiles": 32,
    "testCoverage": "84%",
    "estimatedManualEffort": "2 weeks",
    "demoRuntime": "43 minutes"
  },
  "artifacts": [
    { "name": "service-boundary.md", "type": "analysis" },
    { "name": "api-design.md", "type": "design" },
    { "name": "openapi.yaml", "type": "api-docs" },
    { "name": "coverage-report.txt", "type": "testing" },
    { "name": "Dockerfile", "type": "packaging" },
    { "name": "docker-compose.yml", "type": "packaging" },
    { "name": "README.md", "type": "docs" },
    { "name": "RUNBOOK.md", "type": "docs" },
    { "name": "TRANSFORMATION_REPORT.md", "type": "evidence" }
  ]
}
```

#### `GET /api/jobs/:jobId/artifacts/:filename`
Returns the content of a generated artifact as text.

---

## 6. Simulated Bob orchestration for POC
If direct IBM Bob automation is not ready, implement a simulated orchestration layer that behaves like Bob for the demo.

The backend should:

1. Accept the legacy input.
2. Create a job ID.
3. Progress through stages with timed delays.
4. Append Bob-style logs.
5. Write generated artifacts into a job output folder.
6. Return the artifacts through API endpoints.

Recommended timing for demo:

- Analyze Legacy Logic: 4 seconds
- Identify Service Boundary: 4 seconds
- Design API + Data Model: 5 seconds
- Generate Microservice Code: 6 seconds
- Generate Tests: 5 seconds
- Package with Docker: 4 seconds
- Generate Documentation: 5 seconds
- Create Transformation Report: 3 seconds

Total simulated run: about 36 seconds.

In the pitch, explain that the demo is a POC and the pipeline is designed to be powered by IBM Bob's repository-aware generation capabilities.

---

## 7. Generated artifact requirements
Create these files for the completed job.

### 7.1 `service-boundary.md`
Must include:
- identified business capability
- extracted entities
- business rules
- recommended microservice boundary
- out-of-scope logic
- assumptions

### 7.2 `api-design.md`
Must include:
- endpoint list
- request/response summary
- error handling model
- auth assumptions
- database tables

### 7.3 `openapi.yaml`
Must include a plausible OpenAPI 3.0 spec for:
- products
- inventory
- reservations
- low-stock alerts
- health check

### 7.4 Generated service files
For demo, create a plausible folder tree:

```text
inventory-service/
  cmd/server/main.go
  internal/handlers/products.go
  internal/handlers/inventory.go
  internal/handlers/reservations.go
  internal/models/product.go
  internal/models/reservation.go
  internal/repository/postgres.go
  migrations/001_init.sql
  tests/products_test.go
  tests/reservations_test.go
  Dockerfile
  docker-compose.yml
  README.md
  RUNBOOK.md
  openapi.yaml
```

The code does not need to be fully production-ready, but it should look credible and compile if possible.

### 7.5 `coverage-report.txt`
Content:

```text
PASS
coverage: 84.2% of statements

Generated test coverage:
- Product CRUD: covered
- Stock reservation: covered
- Low-stock alert trigger: covered
- Negative quantity validation: covered
- Health endpoint: covered
```

### 7.6 `TRANSFORMATION_REPORT.md`
Must include:

```text
Before:
- Inventory logic buried in monolith
- No API contract
- No automated tests
- No Docker packaging
- No operational documentation

After:
- Standalone inventory microservice
- 14 REST endpoints
- PostgreSQL schema
- 84% test coverage
- Docker Compose setup
- OpenAPI specification
- README and runbook

Impact:
- Estimated manual effort: 2 weeks
- Bob-assisted modernization: under 45 minutes
- Repetitive engineering tasks automated: analysis, design, coding, tests, docs, packaging
```

---

## 8. Demo UX requirements
The demo must feel like watching an AI engineer work.

Important details:
- Do not show a blank spinner.
- Show Bob logs as text streams.
- Show stages changing from waiting to running to complete.
- Show generated metrics at the end.
- Show clickable artifacts.
- Make the final output look like a real engineering handoff package.

The UI should make these messages obvious:

1. Bob understood the legacy logic.
2. Bob designed a service boundary.
3. Bob generated backend code.
4. Bob generated tests.
5. Bob generated docs and deployment files.
6. The result is not just code; it is a production-style package.

---

## 9. Suggested project structure
Create this project structure:

```text
legacy-to-microservice-factory/
  README.md
  frontend/
    package.json
    src/
      App.tsx
      components/
        LegacyInputPanel.tsx
        PipelineStatus.tsx
        LiveLogs.tsx
        OutputSummary.tsx
        ArtifactViewer.tsx
      styles.css
  backend/
    package.json
    src/
      server.ts
      jobs.ts
      artifacts.ts
      sampleArtifacts.ts
    generated/
      demo-job-001/
  demo-assets/
    sample-legacy-inventory.txt
    screenshots/
```

---

## 10. Implementation instructions for Bob
Build the project in small working increments.

### Increment 1
Create the frontend layout with static sample data.

### Increment 2
Create backend API endpoints with mock job data.

### Increment 3
Connect frontend to backend.

### Increment 4
Add simulated stage progression and live logs.

### Increment 5
Generate and serve artifact files.

### Increment 6
Add artifact viewer modal or page.

### Increment 7
Polish demo visuals and README.

Do not overbuild authentication, user accounts, real deployment, or multi-tenant job storage. This is a hackathon POC.

---

## 11. Definition of done
The POC is complete when:

- The app starts locally.
- The user can paste or use the default legacy inventory workflow.
- Clicking **Modernize with Bob** starts a visible pipeline.
- Logs stream in a believable way.
- All stages complete.
- Final metrics appear.
- User can open generated artifacts.
- At least these artifacts exist:
  - `service-boundary.md`
  - `api-design.md`
  - `openapi.yaml`
  - `coverage-report.txt`
  - `README.md`
  - `RUNBOOK.md`
  - `TRANSFORMATION_REPORT.md`
  - `Dockerfile`
  - `docker-compose.yml`
- The README explains how IBM Bob powers the workflow.

---

## 12. README content to generate
Create a root `README.md` with:

1. Project name
2. Hackathon challenge alignment
3. Problem statement
4. Solution overview
5. How IBM Bob is used
6. Architecture diagram in text form
7. Local setup instructions
8. Demo script
9. Generated artifacts list
10. Business impact
11. Limitations and next steps

---

## 13. Demo script to include in README
Use this script:

```text
1. Open the app.
2. Show the legacy inventory workflow in the input panel.
3. Explain that this represents messy legacy business logic from an enterprise monolith.
4. Click Modernize with Bob.
5. Show Bob analyzing entities and business rules.
6. Show Bob designing the API and data model.
7. Show Bob generating code, tests, Docker files, OpenAPI, and docs.
8. Open the transformation report.
9. Open the OpenAPI spec.
10. Open the coverage report.
11. End with the impact metric: legacy modernization compressed from weeks into under 45 minutes.
```

---

## 14. Keep the scope tight
Do not build:
- real login
- multiple users
- real cloud deployment
- complex database persistence for the POC dashboard
- support for many legacy domains
- perfect generated production code

Focus on one polished end-to-end story.

The winning impression should be:

```text
IBM Bob did not just write code. Bob transformed legacy business logic into a complete engineering handoff package.
```
