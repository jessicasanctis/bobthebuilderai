# Legacy-to-Microservice Factory - Architecture

## System Architecture Diagram

```mermaid
graph TB
    subgraph "Frontend - React + TypeScript + Carbon Design"
        UI[User Interface]
        LIP[LegacyInputPanel]
        PS[PipelineStatus]
        LL[LiveLogs]
        OS[OutputSummary]
        AV[ArtifactViewer]
        API_CLIENT[API Client - Axios]
        
        UI --> LIP
        UI --> PS
        UI --> LL
        UI --> OS
        UI --> AV
        LIP --> API_CLIENT
        PS --> API_CLIENT
        LL --> API_CLIENT
        OS --> API_CLIENT
        AV --> API_CLIENT
    end
    
    subgraph "Backend - Node.js + Express"
        ROUTES[API Routes]
        JM[Job Manager]
        ORCH[Orchestrator]
        AG[Artifact Generator]
        FS[File System]
        
        ROUTES --> JM
        JM --> ORCH
        ORCH --> AG
        AG --> FS
    end
    
    API_CLIENT -->|HTTP REST| ROUTES
    
    subgraph "Generated Artifacts"
        ANALYSIS[service-boundary.md]
        DESIGN[api-design.md]
        OPENAPI[openapi.yaml]
        TESTS[coverage-report.txt]
        REPORT[TRANSFORMATION_REPORT.md]
        DOCS[README.md + RUNBOOK.md]
        DOCKER[Dockerfile + docker-compose.yml]
        CODE[Go Microservice Files]
    end
    
    FS --> ANALYSIS
    FS --> DESIGN
    FS --> OPENAPI
    FS --> TESTS
    FS --> REPORT
    FS --> DOCS
    FS --> DOCKER
    FS --> CODE
    
    style UI fill:#0f62fe
    style ROUTES fill:#0f62fe
    style FS fill:#24a148
```

## Component Interaction Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Orchestrator
    participant FileSystem
    
    User->>Frontend: Enter legacy workflow
    User->>Frontend: Click "Modernize with Bob"
    Frontend->>Backend: POST /api/modernize
    Backend->>Orchestrator: Start job
    Backend-->>Frontend: Return jobId
    
    loop Every 1 second
        Frontend->>Backend: GET /api/jobs/:jobId/status
        Backend-->>Frontend: Current stage, logs, progress
        Frontend->>User: Update UI (stages, logs)
    end
    
    Orchestrator->>Orchestrator: Stage 1: Analyze Legacy Logic (4s)
    Orchestrator->>FileSystem: Generate service-boundary.md
    
    Orchestrator->>Orchestrator: Stage 2: Identify Service Boundary (4s)
    
    Orchestrator->>Orchestrator: Stage 3: Design API + Data Model (5s)
    Orchestrator->>FileSystem: Generate api-design.md
    
    Orchestrator->>Orchestrator: Stage 4: Generate Microservice Code (6s)
    Orchestrator->>FileSystem: Generate Go service files
    
    Orchestrator->>Orchestrator: Stage 5: Generate Tests (5s)
    Orchestrator->>FileSystem: Generate test files + coverage-report.txt
    
    Orchestrator->>Orchestrator: Stage 6: Package with Docker (4s)
    Orchestrator->>FileSystem: Generate Dockerfile + docker-compose.yml
    
    Orchestrator->>Orchestrator: Stage 7: Generate Documentation (5s)
    Orchestrator->>FileSystem: Generate README.md + RUNBOOK.md
    
    Orchestrator->>Orchestrator: Stage 8: Create Transformation Report (3s)
    Orchestrator->>FileSystem: Generate TRANSFORMATION_REPORT.md
    
    Orchestrator->>Backend: Mark job complete
    
    Frontend->>Backend: GET /api/jobs/:jobId/outputs
    Backend-->>Frontend: Metrics + artifact list
    Frontend->>User: Display results
    
    User->>Frontend: Click artifact button
    Frontend->>Backend: GET /api/jobs/:jobId/artifacts/:filename
    Backend->>FileSystem: Read artifact
    FileSystem-->>Backend: File content
    Backend-->>Frontend: Artifact content
    Frontend->>User: Display in modal
```

## Data Model

```mermaid
classDiagram
    class Job {
        +string jobId
        +string projectName
        +string legacyInput
        +string targetLanguage
        +string database
        +boolean generateTests
        +boolean generateDocker
        +boolean generateOpenAPI
        +boolean generateRunbook
        +JobStatus status
        +Stage[] stages
        +string[] logs
        +number progress
        +Metrics metrics
        +Artifact[] artifacts
    }
    
    class Stage {
        +string name
        +StageStatus status
        +number duration
        +string[] logs
    }
    
    class Metrics {
        +number endpoints
        +number generatedFiles
        +string testCoverage
        +string estimatedManualEffort
        +string demoRuntime
    }
    
    class Artifact {
        +string name
        +ArtifactType type
        +string path
        +string content
    }
    
    class JobStatus {
        <<enumeration>>
        WAITING
        RUNNING
        COMPLETE
        FAILED
    }
    
    class StageStatus {
        <<enumeration>>
        WAITING
        RUNNING
        COMPLETE
        FAILED
    }
    
    class ArtifactType {
        <<enumeration>>
        ANALYSIS
        DESIGN
        API_DOCS
        TESTING
        PACKAGING
        DOCS
        EVIDENCE
        CODE
    }
    
    Job "1" --> "8" Stage
    Job "1" --> "1" Metrics
    Job "1" --> "*" Artifact
    Stage --> StageStatus
    Job --> JobStatus
    Artifact --> ArtifactType
```

## Pipeline Stages Detail

```mermaid
stateDiagram-v2
    [*] --> AnalyzeLegacy: Job Started
    
    AnalyzeLegacy --> IdentifyBoundary: 4s
    note right of AnalyzeLegacy
        Parse legacy input
        Extract entities
        Identify business rules
        Generate service-boundary.md
    end note
    
    IdentifyBoundary --> DesignAPI: 4s
    note right of IdentifyBoundary
        Define service scope
        Map entity relationships
        Determine boundaries
    end note
    
    DesignAPI --> GenerateCode: 5s
    note right of DesignAPI
        Design REST endpoints
        Create data models
        Define schemas
        Generate api-design.md
        Generate openapi.yaml
    end note
    
    GenerateCode --> GenerateTests: 6s
    note right of GenerateCode
        Create Go project structure
        Generate handlers
        Generate models
        Generate repository layer
        Generate migrations
    end note
    
    GenerateTests --> PackageDocker: 5s
    note right of GenerateTests
        Generate unit tests
        Generate integration tests
        Create coverage-report.txt
    end note
    
    PackageDocker --> GenerateDocs: 4s
    note right of PackageDocker
        Create Dockerfile
        Create docker-compose.yml
        Configure services
    end note
    
    GenerateDocs --> CreateReport: 5s
    note right of GenerateDocs
        Generate README.md
        Generate RUNBOOK.md
        Add setup instructions
        Add API documentation
    end note
    
    CreateReport --> [*]: 3s
    note right of CreateReport
        Generate TRANSFORMATION_REPORT.md
        Calculate metrics
        Summarize changes
    end note
```

## File System Structure

```
backend/generated/
└── [jobId]/                          # e.g., demo-job-001
    ├── service-boundary.md           # Analysis artifact
    ├── api-design.md                 # Design artifact
    ├── openapi.yaml                  # API specification
    ├── coverage-report.txt           # Test coverage
    ├── TRANSFORMATION_REPORT.md      # Before/after report
    └── inventory-service/            # Generated microservice
        ├── README.md
        ├── RUNBOOK.md
        ├── Dockerfile
        ├── docker-compose.yml
        ├── go.mod
        ├── go.sum
        ├── cmd/
        │   └── server/
        │       └── main.go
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
        └── tests/
            ├── products_test.go
            └── reservations_test.go
```

## API Endpoints

```mermaid
graph LR
    subgraph "API Endpoints"
        POST[POST /api/modernize]
        STATUS[GET /api/jobs/:jobId/status]
        OUTPUTS[GET /api/jobs/:jobId/outputs]
        ARTIFACT[GET /api/jobs/:jobId/artifacts/:filename]
    end
    
    POST -->|Creates| JOB[Job Instance]
    STATUS -->|Returns| PROGRESS[Progress Info]
    OUTPUTS -->|Returns| METRICS[Metrics + Artifacts]
    ARTIFACT -->|Returns| FILE[File Content]
    
    style POST fill:#0f62fe
    style STATUS fill:#24a148
    style OUTPUTS fill:#24a148
    style ARTIFACT fill:#24a148
```

## Technology Stack Layers

```mermaid
graph TB
    subgraph "Presentation Layer"
        CARBON[IBM Carbon Design System]
        REACT[React 18 + TypeScript]
        VITE[Vite Build Tool]
    end
    
    subgraph "Application Layer"
        COMPONENTS[UI Components]
        STATE[State Management]
        API_CLIENT[API Client]
    end
    
    subgraph "API Layer"
        EXPRESS[Express Server]
        ROUTES[REST Routes]
        MIDDLEWARE[CORS + JSON]
    end
    
    subgraph "Business Logic Layer"
        JOB_MGR[Job Manager]
        ORCHESTRATOR[Pipeline Orchestrator]
        GENERATOR[Artifact Generator]
    end
    
    subgraph "Data Layer"
        TEMPLATES[Template Engine]
        FILE_SYS[File System]
    end
    
    CARBON --> REACT
    REACT --> VITE
    VITE --> COMPONENTS
    COMPONENTS --> STATE
    STATE --> API_CLIENT
    
    API_CLIENT -->|HTTP| EXPRESS
    EXPRESS --> ROUTES
    ROUTES --> MIDDLEWARE
    MIDDLEWARE --> JOB_MGR
    JOB_MGR --> ORCHESTRATOR
    ORCHESTRATOR --> GENERATOR
    GENERATOR --> TEMPLATES
    TEMPLATES --> FILE_SYS
    
    style CARBON fill:#0f62fe
    style EXPRESS fill:#0f62fe
    style FILE_SYS fill:#24a148
```

## Deployment Architecture (Local Development)

```mermaid
graph TB
    subgraph "Developer Machine"
        subgraph "Frontend Container"
            VITE_DEV[Vite Dev Server]
            PORT_5173[Port 5173]
        end
        
        subgraph "Backend Container"
            NODE_SERVER[Node.js Server]
            PORT_3001[Port 3001]
        end
        
        subgraph "File System"
            GENERATED[generated/]
            TEMPLATES[templates/]
        end
        
        BROWSER[Web Browser]
    end
    
    BROWSER -->|HTTP| VITE_DEV
    VITE_DEV -->|Proxy API| NODE_SERVER
    NODE_SERVER --> GENERATED
    NODE_SERVER --> TEMPLATES
    
    style BROWSER fill:#0f62fe
    style VITE_DEV fill:#24a148
    style NODE_SERVER fill:#24a148
```

## Security Considerations

```mermaid
mindmap
    root((Security))
        Input Validation
            Sanitize legacy input
            Validate project names
            Check file paths
        CORS Configuration
            Allow frontend origin
            Restrict methods
        File System Safety
            Prevent path traversal
            Validate filenames
            Limit file sizes
        Rate Limiting
            Prevent abuse
            Limit concurrent jobs
        Error Handling
            No sensitive data in errors
            Log security events
```

## Performance Optimization

```mermaid
graph LR
    subgraph "Frontend Optimizations"
        LAZY[Lazy Loading]
        MEMO[React.memo]
        DEBOUNCE[Debounced Polling]
    end
    
    subgraph "Backend Optimizations"
        ASYNC[Async Operations]
        CACHE[In-Memory Cache]
        STREAM[Streaming Responses]
    end
    
    subgraph "Build Optimizations"
        TREE_SHAKE[Tree Shaking]
        CODE_SPLIT[Code Splitting]
        MINIFY[Minification]
    end
    
    LAZY --> FAST_LOAD[Fast Initial Load]
    MEMO --> LESS_RENDER[Fewer Re-renders]
    DEBOUNCE --> LESS_REQUESTS[Reduced API Calls]
    
    ASYNC --> NON_BLOCK[Non-blocking]
    CACHE --> FAST_RESPONSE[Fast Responses]
    STREAM --> REAL_TIME[Real-time Updates]
    
    TREE_SHAKE --> SMALL_BUNDLE[Smaller Bundle]
    CODE_SPLIT --> LAZY_LOAD[Lazy Loading]
    MINIFY --> FAST_DOWNLOAD[Fast Download]
```

---

This architecture provides a clear, scalable foundation for the Legacy-to-Microservice Factory POC while maintaining simplicity for hackathon demonstration purposes.