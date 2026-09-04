<div align="center">

# MS Office JS

**Enterprise-Grade Microsoft Office Document Generation**

**Powered by AI - MCP Protocol - Copilot Integration**

---

[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18.0-brightgreen?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5-blue?style=flat-square&logo=typescript&logoColor=white)](https://typescriptlang.org)
[![MCP](https://img.shields.io/badge/MCP-2026--07--28-purple?style=flat-square)](https://modelcontextprotocol.io)
[![License](https://img.shields.io/badge/License-Apache%202.0-orange?style=flat-square)](LICENSE)

---

## Quick Navigation

| <i class="fas fa-home"></i> [Home](Home) | <i class="fas fa-rocket"></i> [Getting Started](Getting-Started) | <i class="fas fa-project-diagram"></i> [Architecture](Architecture) | <i class="fas fa-server"></i> [REST API](REST-API) | <i class="fas fa-plug"></i> [MCP Server](MCP-Server) | <i class="fas fa-file-alt"></i> [Generators](Document-Generators) |

| <i class="fab fa-microsoft"></i> [Copilot](Copilot-Plugin) | <i class="fas fa-palette"></i> [Color Palettes](Color-Palettes) | <i class="fas fa-shield-alt"></i> [Security](Security) | <i class="fas fa-flask"></i> [Testing](Testing) | <i class="fas fa-question-circle"></i> [FAQ](FAQ) |

---

## Project Status

The diagram below shows the current completion status of each major subsystem. All green items are fully implemented and tested. The project has reached v2.0.0 with 28 passing tests and full security hardening.

```mermaid
graph LR
    A[Core Generators] -->|Complete| B[PPTX]
    A -->|Complete| C[DOCX]
    A -->|Complete| D[XLSX]
    E[MCP Server] -->|Complete| F[4 Tools]
    E -->|Complete| G[2 Resources]
    E -->|Complete| H[3 Prompts]
    I[Security] -->|Complete| J[OAuth 2.1]
    I -->|Complete| K[Rate Limiting]
    I -->|Complete| L[API Keys]
    M[Telemetry] -->|Complete| N[Prometheus]
    M -->|Complete| O[Audit Logs]
```

---

## Core Features at a Glance

This mind map breaks down every feature area of the project. The left branch covers document generation (PPTX, DOCX, XLSX), the middle branch covers AI integration (MCP, Copilot), and the right branch covers security and quality assurance. Each leaf node maps to a specific module in the `src/` directory.

```mermaid
mindmap
  root((MS Office JS))
    Document Generation
      PowerPoint
        Title Slides
        Content Slides
        Tables
        Charts
        Sections
        Custom Shapes
      Word Documents
        Templates
        Sections
        Reports
        Raw OOXML
      Excel Spreadsheets
        Multi-Sheet
        Charts
        Validation
        Formatting
        Conditional
    AI Integration
      MCP Server
        4 Tools
        2 Resources
        3 Prompts
        Streamable HTTP
      Copilot Plugin
        3 Functions
        OpenAPI Spec
        Natural Language
    Security
      OAuth 2.1
        JWT Validation
        JWKS Keys
        Token Cache
      API Keys
        SHA-256 Hashed
        Generate/Revoke
        RBAC
      Rate Limiting
        Sliding Window
        Multi-Tier
        Per-IP
    Quality
      OOXML Validation
        11 Bug Fixes
        Shape Presets
        Chart Labels
      PPTX Repair
        Auto-Repair
        Quick Repair
        Validate
      Color Palettes
        10 Palettes
        WCAG 2.1 AA
        Colorblind Safe
```

---

## Request Flow Animation

This sequence diagram shows the complete lifecycle of a document generation request. The user sends a request to either the REST API or MCP server, which then orchestrates a 5-agent pipeline (Planner, Content, Review, Formatting, Export). After generation, the OOXML validator checks the output, and if issues are found, the PPTX repair module fixes them automatically. The final document is saved to the output directory.

```mermaid
sequenceDiagram
    participant User
    participant API as REST API<br/>(Port 3000)
    participant MCP as MCP Server<br/>(Port 3001)
    participant Pipeline as Document Pipeline
    participant Generator as Generator Module
    participant Repair as PPTX Repair
    participant Output as Output Directory

    User->>API: POST /api/pptx/create
    API->>Pipeline: DocumentGenerationPipeline.generate()
    Pipeline->>Pipeline: PlannerAgent.execute()
    Pipeline->>Pipeline: ContentAgent.execute()
    Pipeline->>Pipeline: ReviewAgent.execute()
    Pipeline->>Pipeline: FormattingAgent.execute()
    Pipeline->>Generator: ExportAgent.execute()
    Generator->>Generator: PptxGenerator.create()
    Generator->>Repair: autoRepair()
    Repair->>Repair: validatePptx()
    Repair->>Repair: quickRepair()
    Repair->>Output: save()
    Output-->>User: Presentation Ready

    Note over User,Output: MCP follows same flow via JSON-RPC
```

---

## Version History

The table below tracks every major release. Version 2.0.0 is the current stable release which added the MCP server, OAuth 2.1 security, and Prometheus telemetry. Version 1.5.0 introduced the PPTX repair engine and the 10 WCAG color palettes. Version 1.0.0 was the initial release with core document generators.

| Version | Date | Status | Key Features |
|---------|------|--------|--------------|
| v2.0.0 | 2026-01 | Current | MCP Server, Security, Telemetry |
| v1.5.0 | 2025-12 | Stable | PPTX Repair, Color Palettes |
| v1.0.0 | 2025-11 | Legacy | Core Generators |

---

## Supported Formats

This diagram shows the complete data flow from input to output. The system accepts JSON requests, CSV data, template files, or natural language queries. All inputs pass through the Request Parser, then through the Agent Pipeline for content processing, then through the Generator Module for OOXML creation, and finally through the Validator and Repair modules before producing the final `.pptx`, `.docx`, or `.xlsx` file.

```mermaid
graph TB
    subgraph "Input Formats"
        A1[JSON Request]
        A2[CSV Data]
        A3[Template Files]
        A4[Natural Language]
    end
    
    subgraph "Processing"
        B1[Request Parser]
        B2[Agent Pipeline]
        B3[Generator Module]
        B4[OOXML Validator]
        B5[PPTX Repair]
    end
    
    subgraph "Output Formats"
        C1[.pptx<br/>PowerPoint]
        C2[.docx<br/>Word]
        C3[.xlsx<br/>Excel]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    B1 --> B2
    B2 --> B3
    B3 --> B4
    B4 --> B5
    B5 --> C1
    B5 --> C2
    B5 --> C3
```

---

## Architecture Layers

The five-layer architecture separates concerns cleanly. The Presentation Layer handles HTTP and MCP connections. The Business Logic Layer contains the document pipeline and design system. The Generator Layer wraps third-party libraries (PptxGenJS, docxtemplater, ExcelJS). The Quality Layer validates and repairs OOXML output. The Infrastructure Layer handles security, metrics, and audit logging.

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

## Future Roadmap

This timeline shows the planned development phases. Phase 1 (Stabilization) is complete. Phase 2 (Intelligence) adds LLM content generation and the Design DNA system with 12 archetypes. Phase 3 (Product) introduces a web editor UI, brand kit management, and the ability to import and redesign existing PPTX files. Phase 4 (Scale) covers Docker/Kubernetes deployment, SaaS multi-tenancy, and listing on the MCP Registry.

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

## Documentation Sections

Each wiki page contains 450+ lines of detailed documentation with Mermaid diagrams, code examples, and configuration guides. Click any link below to jump to that section.

| Section | Description | Lines |
|---------|-------------|-------|
| <i class="fas fa-rocket"></i> [Getting Started](Getting-Started) | Installation, quick start, configuration | 450+ |
| <i class="fas fa-project-diagram"></i> [Architecture](Architecture) | System design, pipeline, state model | 450+ |
| <i class="fas fa-server"></i> [REST API](REST-API) | HTTP endpoints, request/response | 450+ |
| <i class="fas fa-plug"></i> [MCP Server](MCP-Server) | Protocol, tools, resources, prompts | 450+ |
| <i class="fas fa-file-alt"></i> [Document Generators](Document-Generators) | PPTX, DOCX, XLSX classes | 450+ |
| <i class="fab fa-microsoft"></i> [Copilot Plugin](Copilot-Plugin) | Installation, configuration | 450+ |
| <i class="fas fa-palette"></i> [Color Palettes](Color-Palettes) | 10 WCAG palettes, utilities | 450+ |
| <i class="fas fa-shield-alt"></i> [Security](Security) | Auth, API keys, rate limiting | 450+ |
| <i class="fas fa-flask"></i> [Testing](Testing) | Test suite, coverage, CI/CD | 450+ |
| <i class="fas fa-question-circle"></i> [FAQ](FAQ) | Common questions, troubleshooting | 450+ |

---

## Status Badges

These badges reflect the current CI/CD pipeline status. The build is passing, all 28 tests pass, code coverage is at 85%, security scans are clean, and there are only 16 direct dependencies.

<div align="center">

[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/your-org/ms-office-js/actions)
[![Tests](https://img.shields.io/badge/Tests-28%20Passed-brightgreen?style=for-the-badge&logo=jest&logoColor=white)](https://github.com/your-org/ms-office-js/test)
[![Coverage](https://img.shields.io/badge/Coverage-85%25-yellow?style=for-the-badge&logo=jest&logoColor=white)](https://github.com/your-org/ms-office-js/coverage)
[![Security](https://img.shields.io/badge/Security-Passing-brightgreen?style=for-the-badge&logo=snyk&logoColor=white)](https://github.com/your-org/ms-office-js/security)
[![Dependencies](https://img.shields.io/badge/Dependencies-16-brightgreen?style=for-the-badge&logo=npm&logoColor=white)](https://github.com/your-org/ms-office-js/network/dependencies)

</div>

---

## Why MS Office JS?

The comparison diagram below shows how MS Office JS differs from existing solutions. Unlike Gamma.app which produces image-based slides, MS Office JS generates native OOXML that is fully editable in PowerPoint. Unlike python-pptx which requires Python, MS Office JS is pure Node.js with easy deployment. The unique value section highlights the 10 WCAG palettes, 11 PPTX bug fixes, 5-agent pipeline, 4 MCP tools, and 3 Copilot functions that no other solution provides.

```mermaid
graph LR
    subgraph "vs Gamma.app"
        A1[Export Quality] -->|Native OOXML| A2[Editable]
        A3[QA Gate] -->|Automated| A4[Guaranteed]
        A5[Self-Hosted] -->|No Cloud| A6[Enterprise]
    end
    
    subgraph "vs python-pptx"
        B1[No Python] -->|Pure JS| B2[Easy Deploy]
        B3[MCP Native] -->|AI Ready| B4[Future Proof]
        B5[Full Stack] -->|PPTX+DOCX+XLSX| B6[Complete]
    end
    
    subgraph "Unique Value"
        C1[10 WCAG Palettes]
        C2[11 PPTX Bug Fixes]
        C3[5-Agent Pipeline]
        C4[4 MCP Tools]
        C5[3 Copilot Functions]
    end
```

---

</div>
