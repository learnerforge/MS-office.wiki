# Architecture

## System Design and Pipeline

MS Office JS follows a layered architecture with clear separation of concerns, enabling maintainability, testability, and scalability. Each layer has a single responsibility and communicates only with adjacent layers through well-defined interfaces.

---

## Architecture Principles

The four core principles guide every design decision in the project. Separation of Concerns means each module handles one thing. Single Responsibility means each class has one job. Dependency Inversion means high-level modules do not depend on low-level modules. Open/Closed means modules are open for extension but closed for modification. These principles are implemented through design patterns: Agent Pipeline for document generation, Strategy Pattern for generator selection, Factory Pattern for document creation, and Observer Pattern for telemetry events.

```mermaid
graph TB
    subgraph "Core Principles"
        A1[Separation of Concerns]
        A2[Single Responsibility]
        A3[Dependency Inversion]
        A4[Open/Closed Principle]
    end
    
    subgraph "Design Patterns"
        B1[Agent Pipeline]
        B2[Strategy Pattern]
        B3[Factory Pattern]
        B4[Observer Pattern]
    end
    
    subgraph "Quality Attributes"
        C1[Performance]
        C2[Security]
        C3[Reliability]
        C4[Scalability]
    end
    
    A1 --> B1
    A2 --> B2
    A3 --> B3
    A4 --> B4
    
    B1 --> C1
    B2 --> C2
    B3 --> C3
    B4 --> C4
```

---

## System Layers

The five-layer architecture separates the system into distinct responsibilities. The Presentation Layer at the top handles all inbound connections (REST API, MCP, Copilot). The Business Logic Layer contains the 5-agent document pipeline, the 12-archetype design system, and the WCAG-compliant color engine. The Generator Layer wraps third-party libraries (PptxGenJS, docxtemplater, ExcelJS) behind a uniform interface. The Quality Layer validates OOXML output, repairs PPTX files, and checks WCAG compliance. The Infrastructure Layer at the bottom handles security, metrics, and audit logging.

```mermaid
graph TB
    subgraph "Presentation Layer"
        A1[REST API<br/>Express.js]
        A2[MCP Server<br/>JSON-RPC]
        A3[Copilot Plugin<br/>OpenAPI]
    end
    
    subgraph "Business Logic Layer"
        B1[Document Pipeline<br/>5 Agents]
        B2[Design System<br/>12 Archetypes]
        B3[Color Engine<br/>WCAG Compliant]
    end
    
    subgraph "Generator Layer"
        C1[PptxGenerator<br/>PptxGenJS]
        C2[DocxGenerator<br/>docxtemplater]
        C3[XlsxGenerator<br/>ExcelJS]
    end
    
    subgraph "Quality Layer"
        D1[OOXML Validator<br/>63 Presets]
        D2[PPTX Repair<br/>11 Fixes]
        D3[WCAG Checker<br/>4.5:1 Ratio]
    end
    
    subgraph "Infrastructure Layer"
        E1[Security<br/>OAuth 2.1]
        E2[Telemetry<br/>Prometheus]
        E3[Audit<br/>JSONL Logs]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    
    B1 --> C1
    B1 --> C2
    B1 --> C3
    
    C1 --> D1
    C1 --> D2
    C1 --> D3
    
    B1 --> E1
    B1 --> E2
    B1 --> E3
```

---

## Document Pipeline

The document pipeline is the core processing engine, implementing a 5-agent architecture. Each agent receives input from the previous agent, performs its specific task, and passes output to the next agent. This linear flow makes the pipeline easy to understand, test, and debug.

```mermaid
graph TB
    subgraph "Input"
        A1[User Request]
        A2[JSON Payload]
        A3[Natural Language]
    end
    
    subgraph "Pipeline Agents"
        B1[PlannerAgent<br/>Intent Analysis]
        B2[ContentAgent<br/>Content Generation]
        B3[ReviewAgent<br/>Quality Check]
        B4[FormattingAgent<br/>Style Application]
        B5[ExportAgent<br/>Document Generation]
    end
    
    subgraph "Output"
        C1[.pptx]
        C2[.docx]
        C3[.xlsx]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    
    B1 --> B2
    B2 --> B3
    B3 --> B4
    B4 --> B5
    
    B5 --> C1
    B5 --> C2
    B5 --> C3
```

### Agent Responsibilities

Each agent in the pipeline has a clearly defined input, output, and responsibility. The PlannerAgent analyzes the user's intent and creates a document plan (structure, slide count, section headers). The ContentAgent takes the plan and generates or selects content (text, tables, charts). The ReviewAgent validates quality and checks constraints (word count, tone, completeness). The FormattingAgent applies styles, colors, and fonts from the Design DNA. The ExportAgent generates the final native OOXML output.

| Agent | Input | Output | Responsibility |
|-------|-------|--------|----------------|
| **PlannerAgent** | User intent | Document plan | Analyzes request, determines structure |
| **ContentAgent** | Document plan | Content spec | Generates or selects content |
| **ReviewAgent** | Content spec | Reviewed spec | Validates quality, checks constraints |
| **FormattingAgent** | Reviewed spec | Formatted spec | Applies styles, colors, fonts |
| **ExportAgent** | Formatted spec | Document | Generates native OOXML output |

---

## State Model

The document pipeline follows a finite state machine with 6 states. The system starts in Idle. When a request arrives, it transitions to Planning. After the plan is created, it moves to ContentGeneration. Once content is generated, it enters Review. If the content passes review, it moves to Formatting. If not, it loops back to ContentGeneration for revision. After formatting, it transitions to Export. If export fails, it loops back to Formatting for retry. On success, it returns to Idle.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Planning: Request Received
    Planning --> ContentGeneration: Plan Created
    ContentGeneration --> Review: Content Generated
    Review --> Formatting: Content Approved
    Review --> ContentGeneration: Revision Needed
    Formatting --> Export: Formatting Complete
    Export --> Idle: Document Generated
    Export --> Formatting: Export Failed
```

### State Transitions

This diagram shows the state machine with the events that trigger each transition. The REQUEST_RECEIVED event moves from Idle to Planning. PLAN_CREATED moves to ContentGeneration. CONTENT_GENERATED moves to Review. CONTENT_APPROVED moves to Formatting. FORMATTING_COMPLETE moves to Export. DOCUMENT_GENERATED returns to Idle. Failed states loop back to their previous state for retry.

```mermaid
graph TB
    subgraph "State Machine"
        A[Idle] -->|Request| B[Planning]
        B -->|Plan| C[ContentGeneration]
        C -->|Content| D[Review]
        D -->|Approved| E[Formatting]
        D -->|Revision| C
        E -->|Formatted| F[Export]
        F -->|Success| A
        F -->|Failed| E
    end
    
    subgraph "Events"
        G[REQUEST_RECEIVED]
        H[PLAN_CREATED]
        I[CONTENT_GENERATED]
        J[CONTENT_APPROVED]
        K[FORMATTING_COMPLETE]
        L[DOCUMENT_GENERATED]
    end
```

---

## Design System

The Design System defines 12 visual archetypes, each with a complete set of design tokens. The archetypes cover common business document styles: Consulting Light for strategy decks, Corporate Dark for executive presentations, Startup Vibrant for pitch decks, Academic for research papers, Minimalist for clean layouts, Editorial for magazine-style, Finance for quarterly reports, Healthcare for medical presentations, Tech Dark for developer docs, Government for official documents, Nonprofit for impact reports, and Creative Bold for marketing materials. Token Resolution converts archetype tokens into concrete values for colors, typography, spacing, and shadows.

```mermaid
graph TB
    subgraph "12 Archetypes"
        A1[Consulting Light]
        A2[Corporate Dark]
        A3[Startup Vibrant]
        A4[Academic]
        A5[Minimalist]
        A6[Editorial]
        A7[Finance]
        A8[Healthcare]
        A9[Tech Dark]
        A10[Government]
        A11[Nonprofit]
        A12[Creative Bold]
    end
    
    subgraph "Token Resolution"
        B1[Color Tokens]
        B2[Typography Tokens]
        B3[Spacing Tokens]
        B4[Shadow Tokens]
    end
    
    subgraph "WCAG Enforcement"
        C1[Contrast Ratio 4.5:1]
        C2[Colorblind Safe]
        C3[Font Size >= 12pt]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    A5 --> B1
    A6 --> B1
    A7 --> B1
    A8 --> B1
    A9 --> B1
    A10 --> B1
    A11 --> B1
    A12 --> B1
    
    B1 --> C1
    B2 --> C3
    B3 --> C3
```

---

## Color Engine

The color engine provides 10 WCAG-compliant color palettes designed for different use cases. Corporate Navy and Dark Executive suit finance and consulting. Modern Teal and Soft Sage work for healthcare and sustainability. Startup Vibrant and Coral Minimal target tech and consumer brands. Forest Green and Midnight Blue serve government and energy sectors. All palettes follow the 60-30-10 color rule (60% primary, 30% secondary, 10% accent), enforce WCAG 2.1 AA compliance with 4.5:1 minimum contrast, are colorblind-safe, and support both dark and light modes.

```mermaid
graph TB
    subgraph "10 WCAG Palettes"
        A1[Corporate Navy]
        A2[Modern Teal]
        A3[Dark Executive]
        A4[Forest Green]
        A5[Warm Neutral]
        A6[Deep Purple]
        A7[Slate Copper]
        A8[Soft Sage]
        A9[Midnight Blue]
        A10[Coral Minimal]
    end
    
    subgraph "Color Rules"
        B1[60-30-10 Rule]
        B2[WCAG 2.1 AA]
        B3[Colorblind Safe]
    end
    
    subgraph "Output"
        C1[PPTX Colors]
        C2[XLSX Formatting]
        C3[DOCX Styles]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    A5 --> B1
    A6 --> B1
    A7 --> B1
    A8 --> B1
    A9 --> B1
    A10 --> B1
    
    B1 --> C1
    B1 --> C2
    B1 --> C3
```

---

## Quality Layer

The quality layer is a three-stage gate that every document must pass before delivery. The OOXML Validator checks 63 presets covering shape presets, chart labels, table structure, image formats, and font embedding. The PPTX Repair engine fixes 11 known bugs including shape preset mismatches, missing chart labels, and table structure issues. The WCAG Checker verifies contrast ratios, font sizes, and alt text. If the QA gate fails, the document loops through the repair pipeline and is re-validated.

```mermaid
graph TB
    subgraph "OOXML Validator"
        A1[63 Presets]
        A2[Shape Validation]
        A3[Chart Validation]
        A4[Table Validation]
    end
    
    subgraph "PPTX Repair"
        B1[11 Bug Fixes]
        B2[Auto-Repair]
        B3[Quick Repair]
    end
    
    subgraph "WCAG Checker"
        C1[Contrast Ratio]
        C2[Font Size]
        C3[Alt Text]
    end
    
    A1 --> D1[Quality Gate]
    B1 --> D1
    C1 --> D1
    
    D1 -->|Pass| E1[Document Output]
    D1 -->|Fail| E2[Repair Loop]
    E2 --> D1
```

---

## Security Architecture

The security architecture is defense-in-depth with four layers. Authentication uses OAuth 2.1 with JWT validation via JWKS keys and a token cache for performance. Authorization uses SHA-256 hashed API keys with RBAC scopes and expiration dates. Protection includes sliding window rate limiting (multi-tier, per-IP), Helmet security headers, CORS origin allowlisting, and DNS rebinding protection via host validation. Audit logging writes JSONL logs for tool execution, HTTP requests, and security events with 90-day retention.

```mermaid
graph TB
    subgraph "Authentication"
        A1[OAuth 2.1]
        A2[JWT Validation]
        A3[JWKS Keys]
        A4[Token Cache]
    end
    
    subgraph "Authorization"
        B1[API Keys]
        B2[SHA-256 Hashed]
        B3[RBAC Scopes]
        B4[Expiration]
    end
    
    subgraph "Protection"
        C1[Rate Limiting]
        C2[Sliding Window]
        C3[Multi-Tier]
        C4[Per-IP]
        
        C5[Helmet]
        C6[Security Headers]
        
        C7[CORS]
        C8[Origin Allowlist]
    end
    
    subgraph "Audit"
        D1[JSONL Logs]
        D2[Tool Execution]
        D3[HTTP Requests]
        D4[90-Day Retention]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    
    B1 --> C1
    B1 --> C5
    B1 --> C7
    
    C1 --> D1
    C5 --> D1
    C7 --> D1
```

---

## Telemetry Architecture

The telemetry system collects metrics at every layer of the architecture. HTTP request metrics track latency, status codes, and throughput. Tool call metrics track MCP tool usage. Document generation metrics track success rates and file sizes. Error rate metrics track failure patterns. All metrics are collected by prom-client and exposed as Prometheus counters, histograms, and gauges. Grafana dashboards visualize the metrics and alerts fire on anomalies.

```mermaid
graph TB
    subgraph "Metrics Collection"
        A1[HTTP Requests]
        A2[Tool Calls]
        A3[Document Generation]
        A4[Error Rates]
    end
    
    subgraph "Prometheus"
        B1[Counters]
        B2[Histograms]
        B3[Gauges]
    end
    
    subgraph "Visualization"
        C1[Grafana]
        C2[Dashboards]
        C3[Alerts]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B2
    A4 --> B2
    
    B1 --> C1
    B2 --> C1
    B3 --> C1
    
    C1 --> C2
    C1 --> C3
```

---

## Data Flow

This sequence diagram traces a complete request from the user through the entire system. The user sends a POST request to the REST API. The API hands off to the Document Pipeline. The pipeline runs all 5 agents in sequence (Planner, Content, Review, Formatting, Export). The ExportAgent calls the Generator Module (PptxGenerator, DocxGenerator, or XlsxGenerator). The Generator passes the output through the Validator, then through the Repair engine, and finally saves to the output directory. The document path is returned to the user.

```mermaid
sequenceDiagram
    participant User
    participant API as REST API
    participant Pipeline as Document Pipeline
    participant Generator as Generator
    participant Validator as Validator
    participant Repair as Repair
    participant Output as Output

    User->>API: POST /api/pptx/create
    API->>Pipeline: generate()
    Pipeline->>Pipeline: PlannerAgent
    Pipeline->>Pipeline: ContentAgent
    Pipeline->>Pipeline: ReviewAgent
    Pipeline->>Pipeline: FormattingAgent
    Pipeline->>Generator: ExportAgent
    Generator->>Validator: validate()
    Validator->>Repair: autoRepair()
    Repair->>Output: save()
    Output-->>User: Document Ready
```

---

## Deployment Architecture

The system supports three deployment modes. Single Server mode runs all components on one machine with Node.js. Load Balanced mode uses a load balancer in front of multiple API and MCP instances for horizontal scaling. Containerized mode uses Docker Compose for local development, Kubernetes for production orchestration, and Helm charts for declarative deployment configuration.

```mermaid
graph TB
    subgraph "Single Server"
        A1[Node.js API]
        A2[Node.js MCP]
        A3[Python Service]
        A4[PostgreSQL]
    end
    
    subgraph "Load Balanced"
        B1[Load Balancer]
        B2[API Instance 1]
        B3[API Instance 2]
        B4[MCP Instance 1]
        B5[MCP Instance 2]
    end
    
    subgraph "Containerized"
        C1[Docker Compose]
        C2[Kubernetes]
        C3[Helm Charts]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    
    B1 --> B2
    B1 --> B3
    B1 --> B4
    B1 --> B5
    
    B2 --> C1
    B3 --> C1
    B4 --> C1
    B5 --> C1
    
    C1 --> C2
    C2 --> C3
```

---

## Error Handling

The system defines six error types, each mapped to an HTTP status code. ValidationError (400) indicates invalid request parameters. AuthenticationError (401) indicates missing or invalid credentials. AuthorizationError (403) indicates insufficient permissions. RateLimitError (429) indicates too many requests. GenerationError (500) indicates an internal server error. RepairError (503) indicates the repair service is temporarily unavailable.

```mermaid
graph TB
    subgraph "Error Types"
        A1[ValidationError]
        A2[AuthenticationError]
        A3[AuthorizationError]
        A4[RateLimitError]
        A5[GenerationError]
        A6[RepairError]
    end
    
    subgraph "Error Responses"
        B1[400 Bad Request]
        B2[401 Unauthorized]
        B3[403 Forbidden]
        B4[429 Too Many Requests]
        B5[500 Internal Server Error]
        B6[503 Service Unavailable]
    end
    
    A1 --> B1
    A2 --> B2
    A3 --> B3
    A4 --> B4
    A5 --> B5
    A6 --> B6
```

---

## Future Architecture

The architecture will expand in three phases. Phase 2 adds the LLM Provider Interface (supporting OpenAI, Anthropic, Azure, and local models), the Design DNA System (12 archetypes with token resolution), and AI Image Generation. Phase 3 adds the Web Editor UI (React frontend with live preview), Brand Kits (multi-tenant org-level DNA), and Import/Redesign (PPTX ingest via python-pptx). Phase 4 adds Docker/Kubernetes deployment, SaaS multi-tenancy with OIDC and SOC2, and MCP Registry listing.

```mermaid
graph TB
    subgraph "Phase 2: Intelligence"
        A1[LLM Provider Interface]
        A2[Design DNA System]
        A3[AI Image Generation]
    end
    
    subgraph "Phase 3: Product"
        B1[Web Editor UI]
        B2[Brand Kits]
        B3[Import/Redesign]
    end
    
    subgraph "Phase 4: Scale"
        C1[Docker/K8s]
        C2[SaaS Multi-Tenancy]
        C3[MCP Registry]
    end
    
    A1 --> B1
    A2 --> B2
    A3 --> B3
    
    B1 --> C1
    B2 --> C2
    B3 --> C3
```
