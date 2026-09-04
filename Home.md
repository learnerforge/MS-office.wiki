# MS Office JS

## Enterprise-Grade Microsoft Office Document Generation Platform

MS Office JS is a comprehensive, production-ready platform for generating Microsoft Office documents programmatically. Built with Node.js and TypeScript, it provides native OOXML output (not images) with AI integration through the Model Context Protocol (MCP).

---

## Core Value Proposition

The diagram below compares MS Office JS against existing alternatives. Unlike Gamma.app which produces image-based slides that cannot be edited, MS Office JS generates native OOXML that opens directly in PowerPoint, Word, and Excel. Unlike python-pptx which requires a Python runtime, MS Office JS is pure Node.js with a single `npm install`. Unlike Google Slides which locks you into the cloud, MS Office JS is fully self-hosted with zero egress.

```mermaid
graph TB
    subgraph "What Makes Us Different"
        A1[Native OOXML<br/>Not Images]
        A2[QA-Gated<br/>Not Hope-Based]
        A3[Self-Hosted<br/>Not Cloud-Locked]
        A4[MCP-Native<br/>Not Website]
        A5[Enterprise-Grade<br/>Security First]
    end
    
    subgraph "vs Alternatives"
        B1[Gamma.app<br/>Images Only]
        B2[python-pptx<br/>Python Required]
        B3[Google Slides<br/>Cloud Locked]
        B4[Manual Creation<br/>Time Consuming]
    end
    
    A1 --> B1
    A2 --> B2
    A3 --> B3
    A4 --> B4
    A5 --> B4
```

---

## Project Status

The table below shows the current health of the project. Version 2.0.0 is the latest stable release. The build is passing, all 28 tests pass across 4 test files, code coverage is at 85%, security scans are clean, and there are only 16 direct dependencies.

| Metric | Value | Status |
|--------|-------|--------|
| **Version** | v2.0.0 | Current |
| **Build** | Passing | Green |
| **Tests** | 28/28 | Passing |
| **Coverage** | 85% | Good |
| **Security** | Passing | Green |
| **Dependencies** | 16 | Minimal |

---

## Architecture Overview

This diagram shows the five-layer architecture of the system. The Presentation Layer handles incoming HTTP requests (REST API on port 3000) and MCP connections (port 3001). The Business Logic Layer contains the 5-agent document pipeline, the 12-archetype design system, and the WCAG-compliant color engine. The Generator Layer wraps PptxGenJS, docxtemplater, and ExcelJS. The Quality Layer includes the OOXML validator (63 presets), PPTX repair engine (11 fixes), and WCAG checker (4.5:1 ratio). The Infrastructure Layer handles OAuth 2.1 security, Prometheus telemetry, and JSONL audit logging.

```mermaid
graph TB
    subgraph "Presentation Layer"
        A1[REST API<br/>Port 3000]
        A2[MCP Server<br/>Port 3001]
        A3[Copilot Plugin]
    end
    
    subgraph "Business Logic"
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
    
    subgraph "Infrastructure"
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

## Feature Matrix

This diagram categorizes every feature in the project. Document Generation covers PPTX, DOCX, XLSX, PDF, and speaker notes. AI Integration includes the MCP server, Copilot plugin, LLM content layer, and Design DNA system. Security spans OAuth 2.1, API keys, rate limiting, and audit logs. Quality covers OOXML validation, PPTX repair, WCAG compliance, and the QA gate. Infrastructure includes telemetry, health checks, the OpenAPI spec, and Docker readiness.

```mermaid
graph TB
    subgraph "Document Generation"
        A1[PPTX]
        A2[DOCX]
        A3[XLSX]
        A4[PDF]
        A5[Notes]
    end
    
    subgraph "AI Integration"
        B1[MCP Server]
        B2[Copilot Plugin]
        B3[LLM Content]
        B4[Design DNA]
    end
    
    subgraph "Security"
        C1[OAuth 2.1]
        C2[API Keys]
        C3[Rate Limiting]
        C4[Audit Logs]
    end
    
    subgraph "Quality"
        D1[OOXML Validation]
        D2[PPTX Repair]
        D3[WCAG Compliance]
        D4[QA Gate]
    end
    
    subgraph "Infrastructure"
        E1[Telemetry]
        E2[Health Check]
        E3[OpenAPI Spec]
        E4[Docker Ready]
    end
```

---

## Getting Started in 3 Steps

Follow these three steps to get the project running locally. Step 1 clones the repository and installs dependencies. Step 2 verifies the server is healthy and all tests pass. Step 3 creates your first PowerPoint presentation via the REST API.

### Step 1: Installation

Clone the repository from GitHub, navigate into the project directory, and install all npm dependencies. This takes about 30 seconds on a fresh machine.

```bash
# Clone the repository
git clone https://github.com/your-org/ms-office-js.git
cd ms-office-js

# Install dependencies
npm install

# Start the server
node src/index.js
```

### Step 2: Verify

Run a health check against the REST API to confirm the server started successfully. Then run the full test suite to verify all 28 test cases pass.

```bash
# Health check
curl http://localhost:3000/api/health

# Run tests
npm test
```

### Step 3: Create Your First Document

Send a POST request to the PPTX creation endpoint with a JSON payload defining your presentation title and slides. The server will generate a native `.pptx` file and return the file path in the response.

```bash
# Create a PowerPoint presentation
curl -X POST http://localhost:3000/api/pptx/create \
  -H "Content-Type: application/json" \
  -d '{
    "title": "My First Presentation",
    "slides": [
      {
        "title": "Welcome",
        "content": "Hello from MS Office JS!"
      }
    ]
  }'
```

---

## Core Features

### 1. Document Generators

The three generator classes produce native OOXML output. PptxGenerator uses PptxGenJS to create PowerPoint files with title slides, content slides, tables, charts, and custom shapes. DocxGenerator uses docxtemplater to produce Word documents with templates, sections, reports, and raw OOXML. XlsxGenerator uses ExcelJS to build Excel spreadsheets with multi-sheet workbooks, charts, data validation, and conditional formatting.

```mermaid
graph TB
    subgraph "PowerPoint"
        A1[Title Slides]
        A2[Content Slides]
        A3[Tables]
        A4[Charts]
        A5[Custom Shapes]
    end
    
    subgraph "Word"
        B1[Templates]
        B2[Sections]
        B3[Reports]
        B4[Raw OOXML]
    end
    
    subgraph "Excel"
        C1[Multi-Sheet]
        C2[Charts]
        C3[Validation]
        C4[Formatting]
    end
```

### 2. AI Integration

The MCP server exposes 4 tools (generate_document, repair_pptx, validate_pptx, get_color_palette) that AI assistants can call via JSON-RPC over Streamable HTTP. The Copilot plugin provides 3 functions (create_presentation, create_document, create_spreadsheet) for Microsoft Office integration. The Design System defines 12 archetypes with resolved tokens for color, typography, spacing, and shadows.

```mermaid
graph TB
    subgraph "MCP Server"
        A1[generate_document]
        A2[repair_pptx]
        A3[validate_pptx]
        A4[get_color_palette]
    end
    
    subgraph "Copilot Plugin"
        B1[create_presentation]
        B2[create_document]
        B3[create_spreadsheet]
    end
    
    subgraph "Design System"
        C1[12 Archetypes]
        C2[Token Resolution]
        C3[WCAG Enforcement]
    end
```

### 3. Security

Authentication supports both API keys (SHA-256 hashed, with RBAC scopes and expiration) and OAuth 2.1 (JWT validation via JWKS keys, with a token cache for performance). Protection includes sliding window rate limiting (multi-tier, per-IP), Helmet security headers, CORS origin allowlisting, and DNS rebinding protection via host validation.

```mermaid
graph TB
    subgraph "Authentication"
        A1[OAuth 2.1]
        A2[JWT Validation]
        A3[JWKS Keys]
    end
    
    subgraph "Authorization"
        B1[API Keys]
        B2[RBAC Scopes]
        B3[Rate Limiting]
    end
    
    subgraph "Protection"
        C1[Helmet Headers]
        C2[CORS]
        C3[DNS Rebinding]
    end
```

---

## Use Cases

### 1. Automated Report Generation

The diagram below shows the automated report flow. Data from any source (database, API, CSV) feeds into a template engine which applies brand-consistent styling. The document generator then produces `.pptx`, `.docx`, or `.xlsx` files ready for distribution.

```mermaid
graph LR
    A[Data Source] --> B[Template Engine]
    B --> C[Document Generator]
    C --> D[.pptx Report]
    C --> E[.docx Report]
    C --> F[.xlsx Report]
```

### 2. AI-Powered Presentations

Natural language input flows through the MCP server, which orchestrates the 5-agent document pipeline. The QA gate checks the output quality, and if it passes, the final `.pptx` is returned. If not, the pipeline loops back for revision.

```mermaid
graph LR
    A[Natural Language] --> B[MCP Server]
    B --> C[Document Pipeline]
    C --> D[QA Gate]
    D --> E[.pptx Output]
```

### 3. Brand Consistent Content

Brand kits define the design DNA (archetype, colors, fonts, spacing). The token resolution engine applies these consistently across all generated documents. Color palettes ensure WCAG compliance. The output is brand-consistent every time.

```mermaid
graph LR
    A[Brand Kit] --> B[Design DNA]
    B --> C[Color Palettes]
    C --> D[Token Resolution]
    D --> E[Brand Consistent Output]
```

---

## Technology Stack

The project uses Node.js 18+ as the runtime and TypeScript 5.5 for type safety. Document generation is handled by PptxGenJS (PPTX), docxtemplater (DOCX), and ExcelJS (XLSX). Security uses Helmet for headers, CORS for origin control, jsonwebtoken for JWT validation, and jwks-rsa for JWKS key fetching. Monitoring uses prom-client for Prometheus metrics and winston for structured logging. Testing uses Jest with code coverage.

```mermaid
graph TB
    subgraph "Runtime"
        A1[Node.js >= 18]
        A2[TypeScript 5.5]
    end
    
    subgraph "Generators"
        B1[PptxGenJS]
        B2[docxtemplater]
        B3[ExcelJS]
    end
    
    subgraph "Security"
        C1[Helmet]
        C2[CORS]
        C3[jsonwebtoken]
        C4[jwks-rsa]
    end
    
    subgraph "Monitoring"
        D1[prom-client]
        D2[winston]
    end
    
    subgraph "Testing"
        E1[Jest]
        E2[Coverage]
    end
```

---

## Documentation

Each wiki page below contains 450+ lines of detailed documentation with Mermaid diagrams, code examples, configuration guides, and troubleshooting tips. Click any link to jump to that section.

| Section | Description | Lines |
|---------|-------------|-------|
| **Getting Started** | Installation, quick start, configuration | 450+ |
| **Architecture** | System design, pipeline, state model | 450+ |
| **REST API** | HTTP endpoints, request/response | 450+ |
| **MCP Server** | Protocol, tools, resources, prompts | 450+ |
| **Document Generators** | PPTX, DOCX, XLSX classes | 450+ |
| **Copilot Plugin** | Installation, configuration | 450+ |
| **Color Palettes** | 10 WCAG palettes, utilities | 450+ |
| **Security** | Auth, API keys, rate limiting | 450+ |
| **Testing** | Test suite, coverage, CI/CD | 450+ |
| **FAQ** | Common questions, troubleshooting | 450+ |

---

## Roadmap

The timeline below shows the four development phases. Phase 1 (Stabilization) is complete and includes the MCP server fix, security hardening, and rate limiting. Phase 2 (Intelligence) adds the LLM content layer, Design DNA system, and AI image generation. Phase 3 (Product) introduces the web editor UI, brand kits, and PPTX import/redesign. Phase 4 (Scale) covers Docker/Kubernetes deployment, SaaS multi-tenancy, and MCP registry listing.

```mermaid
timeline
    title MS Office JS Development Timeline
    section Phase 1 : Stabilization
        MCP Server Fix : Security Hardening : Rate Limiting
    section Phase 2 : Intelligence
        LLM Content Layer : Design DNA : AI Images
    section Phase 3 : Product
        Web Editor : Brand Kits : Import/Redesign
    section Phase 4 : Scale
        Docker/K8s : SaaS Multi-Tenancy : MCP Registry
```

---

## Success Metrics

These four categories define what "done" looks like for the project. Quality targets a PPTEVAL score of 4.3 or higher, zero L0 errors across 100 briefs, and a repair loop of at most 1.5 iterations. Speed targets under 10 seconds p95 without L2 layers and under 25 seconds p95 with L2. Adoption is measured by MCP calls per week and 100% clean open in PowerPoint with zero manual interventions.

```mermaid
graph LR
    subgraph "Quality"
        A1[PPTEVAL >= 4.3]
        A2[0 L0 Errors]
        A3[<= 1.5 Iterations]
    end
    
    subgraph "Speed"
        B1[< 10s p95]
        B2[< 25s p95]
        B3[< 3s First Byte]
    end
    
    subgraph "Adoption"
        C1[MCP Calls/Week]
        C2[100% Open Clean]
        C3[0 Manual Interventions]
    end
```

---

## Community

- **GitHub**: [Repository](https://github.com/your-org/ms-office-js)
- **npm**: [Package](https://www.npmjs.com/package/ms-office-js)
- **Discord**: [Support Server](https://discord.gg/ms-office-js)
- **Twitter**: [@msofficejs](https://twitter.com/msofficejs)

---

## License

Apache License 2.0 - Copyright 2024-2026 MS Office JS Contributors
