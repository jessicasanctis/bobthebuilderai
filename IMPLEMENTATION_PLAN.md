# Legacy-to-Microservice Factory - Implementation Plan

## 🎯 Project Goal
Build a hackathon POC demonstrating IBM Bob's ability to transform legacy business logic into modern, production-ready microservices.

## 📐 Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (React + TypeScript)             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Legacy Input │  │   Pipeline   │  │   Output     │      │
│  │    Panel     │  │    Status    │  │   Summary    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│  ┌──────────────────────────────────────────────────┐      │
│  │           Live Logs & Artifact Viewer             │      │
│  └──────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                    HTTP REST API
                            │
┌─────────────────────────────────────────────────────────────┐
│              Backend (Node.js + Express)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Job Manager  │  │ Orchestrator │  │  Artifact    │      │
│  │              │  │  (Simulated) │  │  Generator   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                              │
│  ┌──────────────────────────────────────────────────┐      │
│  │         File System (Generated Artifacts)         │      │
│  └──────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

## 🏗️ Technology Stack

### Frontend
- **Framework**: React 18 + TypeScript
- **Build Tool**: Vite
- **UI Library**: IBM Carbon Design System v11
- **HTTP Client**: Axios
- **State Management**: React Hooks (useState, useEffect)

### Backend
- **Runtime**: Node.js 18+
- **Framework**: Express + TypeScript
- **CORS**: cors middleware
- **File System**: fs/promises for artifact management

## 📦 Project Structure

```
legacy-to-microservice-factory/
├── README.md                          # Main project documentation
├── IMPLEMENTATION_PLAN.md             # This file
├── BOB_BUILD_SPEC.md                  # Original specification
│
├── frontend/
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   ├── index.html
│   ├── public/
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       ├── types/
│       │   └── index.ts              # TypeScript interfaces
│       ├── components/
│       │   ├── LegacyInputPanel.tsx  # Form with Carbon components
│       │   ├── PipelineStatus.tsx    # 8-stage progress indicator
│       │   ├── LiveLogs.tsx          # Streaming log display
│       │   ├── OutputSummary.tsx     # Metrics and artifact buttons
│       │   └── ArtifactViewer.tsx    # Modal for viewing artifacts
│       ├── services/
│       │   └── api.ts                # API client
│       └── styles/
│           └── App.scss              # Carbon theme customization
│
├── backend/
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── server.ts                 # Express app setup
│       ├── routes/
│       │   └── api.ts                # API endpoints
│       ├── services/
│       │   ├── jobManager.ts         # Job state management
│       │   ├── orchestrator.ts       # Simulated Bob pipeline
│       │   └── artifactGenerator.ts  # Generate sample files
│       ├── templates/
│       │   ├── service-boundary.ts   # Template generators
│       │   ├── api-design.ts
│       │   ├── openapi.ts
│       │   ├── dockerfile.ts
│       │   └── go-service/           # Go microservice templates
│       └── generated/
│           └── [job-id]/             # Generated artifacts per job
│
└── demo-assets/
    ├── sample-legacy-inventory.txt
    └── screenshots/
```

## 🔄 Data Flow

### 1. Job Creation Flow
```
User clicks "Modernize with Bob"
    ↓
Frontend POST /api/modernize
    ↓
Backend creates job with unique ID
    ↓
Backend starts orchestrator (async)
    ↓
Returns jobId to frontend
    ↓
Frontend starts polling /api/jobs/:jobId/status
```

### 2. Pipeline Execution Flow
```
Orchestrator processes 8 stages sequentially:
    1. Analyze Legacy Logic (4s)
    2. Identify Service Boundary (4s)
    3. Design API + Data Model (5s)
    4. Generate Microservice Code (6s)
    5. Generate Tests (5s)
    6. Package with Docker (4s)
    7. Generate Documentation (5s)
    8. Create Transformation Report (3s)

Each stage:
    - Updates job status
    - Appends logs
    - Generates artifacts
    - Waits for configured duration
```

### 3. Artifact Retrieval Flow
```
Pipeline completes
    ↓
Frontend fetches /api/jobs/:jobId/outputs
    ↓
Displays metrics and artifact list
    ↓
User clicks artifact button
    ↓
Frontend fetches /api/jobs/:jobId/artifacts/:filename
    ↓
Displays in ArtifactViewer modal
```

## 🎨 UI Component Details

### LegacyInputPanel
**Carbon Components Used:**
- `TextInput` - Project name
- `TextArea` - Legacy workflow input
- `Dropdown` - Target language, database
- `Checkbox` - Feature toggles
- `Button` - Primary action button

**State:**
- Form values
- Validation errors
- Loading state

### PipelineStatus
**Carbon Components Used:**
- `ProgressIndicator` - 8-stage timeline
- `ProgressStep` - Individual stages
- `InlineLoading` - Active stage indicator

**States per Stage:**
- `waiting` - Not started (gray)
- `running` - In progress (blue, animated)
- `complete` - Finished (green, checkmark)
- `failed` - Error (red, error icon)

### LiveLogs
**Carbon Components Used:**
- `Tile` - Container
- `CodeSnippet` - Log display with monospace font
- Auto-scroll to bottom

**Features:**
- Streaming log messages
- Timestamp prefixes
- Bob-style messages
- Auto-scroll behavior

### OutputSummary
**Carbon Components Used:**
- `Tile` - Metrics cards
- `Button` - Artifact action buttons
- `Tag` - Status indicators

**Displays:**
- Generated endpoints count
- File count
- Test coverage percentage
- Time savings metrics
- Artifact download buttons

### ArtifactViewer
**Carbon Components Used:**
- `Modal` - Full-screen overlay
- `CodeSnippet` - Code display
- `Tabs` - Multiple artifacts

**Features:**
- Syntax highlighting
- Copy to clipboard
- Download option
- Close/navigate controls

## 🔌 API Specification

### POST /api/modernize
**Request:**
```typescript
{
  projectName: string;
  legacyInput: string;
  targetLanguage: 'go' | 'nodejs';
  database: 'postgresql';
  generateTests: boolean;
  generateDocker: boolean;
  generateOpenAPI: boolean;
  generateRunbook: boolean;
}
```

**Response:**
```typescript
{
  jobId: string;
  status: 'started';
}
```

### GET /api/jobs/:jobId/status
**Response:**
```typescript
{
  jobId: string;
  status: 'waiting' | 'running' | 'complete' | 'failed';
  currentStage: string;
  progress: number; // 0-100
  logs: string[];
  stages: Array<{
    name: string;
    status: 'waiting' | 'running' | 'complete' | 'failed';
  }>;
}
```

### GET /api/jobs/:jobId/outputs
**Response:**
```typescript
{
  jobId: string;
  metrics: {
    endpoints: number;
    generatedFiles: number;
    testCoverage: string;
    estimatedManualEffort: string;
    demoRuntime: string;
  };
  artifacts: Array<{
    name: string;
    type: 'analysis' | 'design' | 'api-docs' | 'testing' | 'packaging' | 'docs' | 'evidence';
  }>;
}
```

### GET /api/jobs/:jobId/artifacts/:filename
**Response:** Plain text content of the artifact

## 📝 Generated Artifacts

### Required Artifacts (9 files)
1. **service-boundary.md** - Business capability analysis
2. **api-design.md** - API endpoint specifications
3. **openapi.yaml** - OpenAPI 3.0 specification
4. **coverage-report.txt** - Test coverage summary
5. **TRANSFORMATION_REPORT.md** - Before/after comparison
6. **README.md** - Service documentation
7. **RUNBOOK.md** - Operational guide
8. **Dockerfile** - Container definition
9. **docker-compose.yml** - Multi-container setup

### Sample Go Service Structure (23+ files)
```
inventory-service/
├── cmd/server/main.go
├── internal/
│   ├── handlers/
│   │   ├── products.go
│   │   ├── inventory.go
│   │   └── reservations.go
│   ├── models/
│   │   ├── product.go
│   │   └── reservation.go
│   └── repository/
│       └── postgres.go
├── migrations/
│   └── 001_init.sql
├── tests/
│   ├── products_test.go
│   └── reservations_test.go
├── go.mod
├── go.sum
├── Dockerfile
├── docker-compose.yml
├── README.md
├── RUNBOOK.md
└── openapi.yaml
```

## ⏱️ Stage Timing Configuration

```typescript
const STAGE_TIMINGS = {
  'Analyze Legacy Logic': 4000,
  'Identify Service Boundary': 4000,
  'Design API + Data Model': 5000,
  'Generate Microservice Code': 6000,
  'Generate Tests': 5000,
  'Package with Docker': 4000,
  'Generate Documentation': 5000,
  'Create Transformation Report': 3000
};
// Total: 36 seconds
```

## 🎭 Demo Scenario

### Fixed Input (Inventory Service)
The demo uses a predefined legacy inventory workflow that includes:
- Product management
- Stock reservations
- Low-stock alerts
- Supplier tracking
- Audit logging requirements

### Expected Output
- 14 REST endpoints
- 32 generated files
- 84% test coverage
- Full Docker setup
- Complete documentation

### Key Metrics to Highlight
- **Manual effort**: 2 weeks
- **Bob-assisted time**: Under 45 minutes
- **Automation**: Analysis, design, coding, tests, docs, packaging

## 🚀 Implementation Phases

### Phase 1: Foundation (Tasks 1-4)
- Set up project structure
- Initialize frontend with Vite + React + TypeScript
- Install IBM Carbon Design System
- Initialize backend with Express + TypeScript

### Phase 2: Frontend UI (Tasks 5-10)
- Build all 5 main components
- Implement Carbon Design System integration
- Create responsive layout with Grid
- Add form validation and error handling

### Phase 3: Backend API (Tasks 11-15)
- Implement all 4 API endpoints
- Create job management system
- Build orchestrator with stage progression
- Add logging and error handling

### Phase 4: Artifacts (Tasks 16-25)
- Create all 9 required artifact templates
- Generate sample Go microservice structure
- Implement dynamic artifact generation
- Add file system management

### Phase 5: Integration (Tasks 26-27)
- Connect frontend to backend
- Implement polling mechanism
- Add real-time updates
- Test end-to-end flow

### Phase 6: Polish (Tasks 28-31)
- Create comprehensive README
- Add demo assets
- Final testing and bug fixes
- Performance optimization

## 🎯 Success Criteria

The POC is complete when:
- ✅ App starts with `npm run dev` (frontend) and `npm start` (backend)
- ✅ User can input or use default legacy workflow
- ✅ "Modernize with Bob" button triggers pipeline
- ✅ All 8 stages progress sequentially with timing
- ✅ Logs stream in real-time
- ✅ Metrics display after completion
- ✅ All 9 required artifacts are viewable
- ✅ UI looks professional with IBM Carbon Design
- ✅ README explains setup and demo script
- ✅ Demo runs smoothly in under 1 minute

## 🔧 Development Commands

### Frontend
```bash
cd frontend
npm install
npm run dev          # Start dev server (port 5173)
npm run build        # Production build
npm run preview      # Preview production build
```

### Backend
```bash
cd backend
npm install
npm run dev          # Start with nodemon (port 3001)
npm run build        # Compile TypeScript
npm start            # Run compiled code
```

## 📚 Key Dependencies

### Frontend
- `react` + `react-dom` - UI framework
- `@carbon/react` - IBM Carbon components
- `@carbon/styles` - Carbon styling
- `axios` - HTTP client
- `vite` - Build tool
- `typescript` - Type safety

### Backend
- `express` - Web framework
- `cors` - CORS middleware
- `typescript` - Type safety
- `ts-node` - TypeScript execution
- `nodemon` - Development auto-reload

## 🎨 Design Principles

1. **Authentic IBM Look**: Use Carbon Design System consistently
2. **Progressive Disclosure**: Show information as it becomes available
3. **Real-time Feedback**: Stream logs and update stages live
4. **Professional Output**: Generated artifacts look production-ready
5. **Clear Value Prop**: Emphasize time savings and automation

## 🚫 Out of Scope

- User authentication/authorization
- Multi-user support
- Database persistence
- Cloud deployment
- Multiple legacy domain support
- Real IBM Bob API integration (simulated for POC)
- Production-grade error handling
- Comprehensive test suite

## 📈 Next Steps After POC

1. Integrate real IBM Bob API
2. Add support for multiple legacy domains
3. Implement user authentication
4. Add database for job persistence
5. Create cloud deployment pipeline
6. Add comprehensive testing
7. Support more target languages
8. Add code quality analysis
9. Implement feedback loop for improvements
10. Scale to production workloads

---

**Ready to build!** This plan provides a clear roadmap for creating a polished, demo-ready POC that showcases IBM Bob's capabilities in legacy modernization.