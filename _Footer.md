<div align="center">

---

# MS Office JS

---

## Project Statistics

The pie chart below shows the code distribution across the project. The largest module is the utility layer at 1,077 lines, followed by the test suite at 1,262 lines. The PptxGenerator is the most complex generator at 780 lines, while the Document Pipeline orchestrating the 5 agents weighs in at 982 lines. The total codebase is approximately 7,451 lines across 19 source files.

```mermaid
pie title Code Distribution
    "PptxGenerator" : 780
    "Document Pipeline" : 982
    "MCP Server" : 817
    "REST API" : 375
    "Color Palettes" : 521
    "Security" : 635
    "Telemetry" : 662
    "Utilities" : 1077
    "Tests" : 1262
    "Other" : 500
```

---

## Current Version: v2.0.0

This table summarizes the key project metrics at a glance. All 19 source files are complete, all 28 test cases pass, and the MCP server exposes 4 tools, 9 REST endpoints, 10 color palettes, 11 PPTX bug fixes, and 63 OOXML validation presets.

| Metric | Value | Status |
|--------|-------|--------|
| <i class="fas fa-code"></i> **Total Source Files** | 19 | Complete |
| <i class="fas fa-file-code"></i> **Total Lines of Code** | 7,451 | Complete |
| <i class="fas fa-flask"></i> **Test Files** | 4 | Complete |
| <i class="fas fa-check-double"></i> **Test Cases** | 28 | Complete |
| <i class="fas fa-plug"></i> **MCP Tools** | 4 | Complete |
| <i class="fas fa-server"></i> **REST Endpoints** | 9 | Complete |
| <i class="fas fa-palette"></i> **Color Palettes** | 10 | Complete |
| <i class="fas fa-wrench"></i> **PPTX Bug Fixes** | 11 | Complete |
| <i class="fas fa-shapes"></i> **OOXML Presets** | 63 | Complete |

---

## Roadmap Status

The Gantt chart below tracks development progress across all four phases. Phase 1 (Stabilization) is fully complete. Phase 2 (Intelligence) is actively in progress with the LLM Content Layer, Design DNA System, and AI Image Generation. Phase 3 (Product) and Phase 4 (Scale) are scheduled for Q2 and Q3 2026 respectively.

```mermaid
gantt
    title MS Office JS Development Roadmap
    dateFormat  YYYY-MM-DD
    section Phase 1 : Stabilization
        MCP Server Fix           :done, 2025-11-01, 14d
        Security Hardening       :done, 2025-11-15, 14d
        Rate Limiting            :done, 2025-11-29, 7d
        Documentation            :done, 2025-12-06, 14d
    section Phase 2 : Intelligence
        LLM Content Layer        :active, 2026-01-15, 30d
        Design DNA System        :2026-02-14, 30d
        AI Image Generation     :2026-03-16, 14d
        Scoring Calibration      :2026-03-30, 14d
    section Phase 3 : Product
        Web Editor UI            :2026-04-13, 30d
        Brand Kits              :2026-05-13, 14d
        PPTX Import/Redesign    :2026-05-27, 30d
        PDF Export              :2026-06-26, 7d
    section Phase 4 : Scale
        Docker/K8s              :2026-07-03, 14d
        SaaS Multi-Tenancy      :2026-07-17, 30d
        MCP Registry Listing    :2026-08-16, 14d
        Community Patterns      :2026-08-30, 14d
```

---

## Complete Documentation Map

This diagram shows how all wiki pages relate to each other. The Core Documentation section (Home, Getting Started, Architecture, REST API, MCP Server) forms the foundation. Feature Documentation covers the generators, color palettes, PPTX repair, Copilot plugin, security, and testing. Development documentation includes Contributing, Changelog, and FAQ. External resources link to the GitHub repository, npm package, OpenAPI spec, and MCP protocol docs.

```mermaid
graph TB
    subgraph "Core Documentation"
        A[Home] --> B[Getting Started]
        A --> C[Architecture]
        A --> D[REST API]
        A --> E[MCP Server]
    end
    
    subgraph "Feature Documentation"
        F[Document Generators] --> G[Color Palettes]
        F --> H[PPTX Repair]
        I[Copilot Plugin] --> J[Security]
        I --> K[Testing]
    end
    
    subgraph "Development"
        L[Contributing] --> M[Changelog]
        L --> N[FAQ]
        L --> O[Roadmap]
    end
    
    subgraph "External Resources"
        P[GitHub Repository]
        Q[npm Package]
        R[OpenAPI Spec]
        S[MCP Documentation]
    end
    
    B --> F
    C --> I
    D --> L
    E --> P
```

---

## Future Aspects and Detailed Roadmap

### Phase 2: Intelligence Layer (Q1 2026)

Phase 2 introduces three major subsystems. The LLM Content Layer provides a provider-agnostic interface supporting OpenAI, Anthropic, Azure, and local models. It powers the Outline Agent (topic-to-structure), Content Agent (structure-to-prose), and Speak Agent (slide-to-speaker-notes). The Design DNA System defines 12 visual archetypes (Consulting Light, Corporate Dark, Startup Vibrant, etc.) each with resolved tokens for color, typography, spacing, and shadows. Token resolution enforces WCAG compliance via CIEDE2000 color difference and 4.5:1 contrast ratios. The Scoring Calibration subsystem uses an eval corpus with human-graded examples to fit PPTEVAL weights and establish regression CI gates.

```mermaid
graph TB
    subgraph "LLM Content Layer"
        A1[Provider Interface] --> A2[OpenAI]
        A1 --> A3[Anthropic]
        A1 --> A4[Azure]
        A1 --> A5[Local Models]
        
        A2 --> A6[Outline Agent]
        A3 --> A6
        A4 --> A6
        A5 --> A6
        
        A6 --> A7[Content Agent]
        A6 --> A8[Speak Agent]
    end
    
    subgraph "Design DNA System"
        B1[12 Archetypes] --> B2[Consulting Light]
        B1 --> B3[Corporate Dark]
        B1 --> B4[Startup Vibrant]
        B1 --> B5[Academic]
        B1 --> B6[Minimalist]
        B1 --> B7[Editorial]
        B1 --> B8[Finance]
        B1 --> B9[Healthcare]
        B1 --> B10[Tech Dark]
        B1 --> B11[Government]
        B1 --> B12[Nonprofit]
        
        B2 --> B13[Token Resolution]
        B3 --> B13
        B4 --> B13
        B5 --> B13
        B6 --> B13
        B7 --> B13
        B8 --> B13
        B9 --> B13
        B10 --> B13
        B11 --> B13
        B12 --> B13
        
        B13 --> B14[WCAG Enforcement]
        B14 --> B15[CIEDE2000]
        B14 --> B16[Contrast Ratio]
        B14 --> B17[Color Harmony]
    end
    
    subgraph "Scoring Calibration"
        C1[Eval Corpus] --> C2[Human Grading]
        C2 --> C3[Weight Fitting]
        C3 --> C4[PPTEVAL Calibration]
        C4 --> C5[Regression CI]
    end
```

### Phase 3: Product Surface (Q2 2026)

Phase 3 builds the user-facing product. The Web Editor is a React frontend with a slide list panel, zone editor, live preview, and QA diff view, all backed by the Presentation IR API (`POST /api/pptx/ir/apply`). Brand Kits enable multi-tenant org-level DNA, logo assets, font locking, and palette overrides. The Import/Redesign feature ingests existing PPTX files via python-pptx, extracts them to IR, detects themes, and re-renders using the selected Design DNA archetype. Export formats expand to PDF (via soffice convert), Google Slides (via GAS API), image export (PNG/JPG), and speaker notes documents.

```mermaid
graph TB
    subgraph "Web Editor"
        A1[React Frontend] --> A2[Slide List Panel]
        A1 --> A3[Zone Editor]
        A1 --> A4[Live Preview]
        A1 --> A5[QA Diff View]
        
        A2 --> A6[Presentation IR API]
        A3 --> A6
        A4 --> A6
        A5 --> A6
        
        A6 --> A7[POST /api/pptx/ir/apply]
    end
    
    subgraph "Brand Kits"
        B1[Multi-Tenant] --> B2[Org-Level DNA]
        B1 --> B3[Logo Assets]
        B1 --> B4[Font Locking]
        B1 --> B5[Palette Override]
        
        B2 --> B6[Brand Apply API]
        B3 --> B6
        B4 --> B6
        B5 --> B6
    end
    
    subgraph "Import and Redesign"
        C1[PPTX Ingest] --> C2[python-pptx Parse]
        C2 --> C3[IR Extraction]
        C3 --> C4[Theme Detection]
        C4 --> C5[Redesign via DNA]
        C5 --> C6[Re-render]
    end
    
    subgraph "Export Formats"
        D1[PDF] --> D2[soffice Convert]
        D3[Google Slides] --> D4[GAS API]
        D5[Images] --> D6[PNG/JPG Export]
        D7[Notes] --> D8[Speaker Notes Doc]
    end
```

### Phase 4: Distribution and Scale (Q3 2026)

Phase 4 focuses on distribution and enterprise scale. The MCP Registry listing enables one-click install from Claude Desktop, Copilot, Cursor, and ChatGPT. Docker and Kubernetes deployment uses a three-container architecture (API, MCP, Python) with Helm charts for horizontal scaling. SaaS multi-tenancy adds OIDC authentication, tenant isolation, quota management, billing hooks, and SOC2 compliance. The Community layer introduces a pattern library, archetype packs, template gallery, and a marketplace for community-contributed patterns.

```mermaid
graph TB
    subgraph "MCP Registry"
        A1[Tool Listing] --> A2[Claude Desktop]
        A1 --> A3[Copilot]
        A1 --> A4[Cursor]
        A1 --> A5[ChatGPT]
        
        A2 --> A6[One-Click Install]
        A3 --> A6
        A4 --> A6
        A5 --> A6
    end
    
    subgraph "Docker and K8s"
        B1[Dockerfile] --> B2[API Container]
        B1 --> B3[MCP Container]
        B1 --> B4[Python Container]
        
        B2 --> B5[Helm Chart]
        B3 --> B5
        B4 --> B5
        
        B5 --> B6[Horizontal Scale]
    end
    
    subgraph "SaaS Multi-Tenancy"
        C1[OIDC Auth] --> C2[Tenant Isolation]
        C1 --> C3[Quota Management]
        C1 --> C4[Billing Hooks]
        
        C2 --> C5[SOC2 Compliance]
        C3 --> C5
        C4 --> C5
    end
    
    subgraph "Community"
        D1[Pattern Library] --> D2[Community Patterns]
        D1 --> D3[Archetype Packs]
        D1 --> D4[Template Gallery]
        
        D2 --> D5[Marketplace]
        D3 --> D5
        D4 --> D5
    end
```

---

## Success Metrics

The four metric categories below define what "done" looks like. Quality is measured by PPTEVAL score (target >= 4.3), zero L0 errors across 100 briefs, and a repair loop of at most 1.5 iterations. Speed targets are under 10 seconds p95 without L2 layers, under 25 seconds p95 with L2, and under 3 seconds first byte for API responses. Adoption is tracked by MCP calls per week, 100% clean open in PowerPoint (no repair dialogs), and zero manual interventions. Differentiation is guaranteed by 100% WCAG compliance, 100% native OOXML output, and zero egress for self-hosted deployments.

```mermaid
graph LR
    subgraph "Quality"
        A1[PPTEVAL >= 4.3] --> A2[Eval Corpus]
        A3[0 L0 Errors] --> A4[100 Briefs]
        A5[<= 1.5 Iterations] --> A6[Repair Loop]
    end
    
    subgraph "Speed"
        B1[< 10s p95] --> B2[Without L2]
        B3[< 25s p95] --> B4[With L2]
        B5[< 3s First Byte] --> B6[API Response]
    end
    
    subgraph "Adoption"
        C1[MCP Calls/Week] --> C2[Agent Usage]
        C3[100% Open Clean] --> C4[PowerPoint]
        C4 --> C5[No Repair Dialogs]
    end
    
    subgraph "Differentiation"
        D1[100% WCAG] --> D2[Accessibility]
        D3[100% Native] --> D4[Editable OOXML]
        D5[Zero Egress] --> D6[Self-Hosted]
    end
```

---

## Ecosystem Integration

This diagram shows how MS Office JS fits into the broader AI ecosystem. The top layer represents AI assistants (Microsoft Copilot, Claude Desktop, ChatGPT, Cursor IDE) that connect via the MCP 2026-07-28 protocol or REST API with OpenAPI 3.0.3 specs. The middle layer is the MS Office JS platform with its REST server on port 3000, MCP server on port 3001, and the Document Pipeline. The bottom layer shows the output formats: native `.pptx`, `.docx`, `.xlsx`, and PDF files.

```mermaid
graph TB
    subgraph "AI Assistants"
        A1[Microsoft Copilot]
        A2[Claude Desktop]
        A3[ChatGPT]
        A4[Cursor IDE]
    end
    
    subgraph "Protocols"
        B1[MCP 2026-07-28]
        B2[REST API]
        B3[OpenAPI 3.0.3]
    end
    
    subgraph "MS Office JS"
        C1[REST Server :3000]
        C2[MCP Server :3001]
        C3[Document Pipeline]
    end
    
    subgraph "Outputs"
        D1[PowerPoint .pptx]
        D2[Word .docx]
        D3[Excel .xlsx]
        D4[PDF]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    
    B1 --> C2
    B2 --> C1
    B3 --> C1
    
    C1 --> C3
    C2 --> C3
    
    C3 --> D1
    C3 --> D2
    C3 --> D3
    C3 --> D4
```

---

## Security Posture

The security architecture is defense-in-depth with four layers. Authentication uses OAuth 2.1 with JWT validation, JWKS key rotation, and a token cache for performance. Authorization uses SHA-256 hashed API keys with RBAC scopes and expiration dates. Protection includes sliding window rate limiting (multi-tier, per-IP), Helmet security headers, CORS origin allowlisting, and DNS rebinding protection via host validation. Audit logging writes JSONL logs for tool execution, HTTP requests, and security events with 90-day retention.

```mermaid
graph TB
    subgraph "Authentication"
        A1[OAuth 2.1] --> A2[JWT Validation]
        A1 --> A3[JWKS Keys]
        A1 --> A4[Token Cache]
    end
    
    subgraph "Authorization"
        B1[API Keys] --> B2[SHA-256 Hashed]
        B1 --> B3[RBAC Scopes]
        B1 --> B4[Expiration]
    end
    
    subgraph "Protection"
        C1[Rate Limiting] --> C2[Sliding Window]
        C1 --> C3[Multi-Tier]
        C1 --> C4[Per-IP]
        
        C5[Helmet] --> C6[Security Headers]
        C7[CORS] --> C8[Origin Allowlist]
        C9[DNS Rebinding] --> C10[Host Validation]
    end
    
    subgraph "Audit"
        D1[JSONL Logs] --> D2[Tool Execution]
        D1 --> D3[HTTP Requests]
        D1 --> D4[Security Events]
        D1 --> D5[90-Day Retention]
    end
```

---

## Color Palette System

The 10 WCAG-compliant color palettes are designed for different use cases. Corporate Navy and Dark Executive suit finance and consulting. Modern Teal and Soft Sage work for healthcare and sustainability. Startup Vibrant and Coral Minimal target tech and consumer brands. Forest Green and Midnight Blue serve government and energy sectors. All palettes enforce WCAG 2.1 AA compliance with a minimum 4.5:1 contrast ratio, follow the 60-30-10 color rule, are colorblind-safe, and support both dark and light modes. They integrate directly into PPTX colors, XLSX formatting, DOCX styles, and chart series.

```mermaid
graph LR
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
    
    subgraph "Features"
        B1[WCAG 2.1 AA<br/>4.5:1 Minimum]
        B2[60-30-10 Rule]
        B3[Colorblind Safe]
        B4[Dark/Light Modes]
    end
    
    subgraph "Integration"
        C1[PPTX Colors]
        C2[XLSX Formatting]
        C3[DOCX Styles]
        C4[Chart Series]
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
    B1 --> C4
```

---

## Test Coverage

The test suite consists of 4 test files totaling 1,262 lines. `test.js` (198 lines) covers basic integration for all three generators. `test-comprehensive.js` (547 lines) covers the full component including the document pipeline, design tokens, solver geometry, IR edit audit, and design delegation. `test-pptx-repair.js` (263 lines) tests all 11 repair scenarios. `test-color-palettes.js` (254 lines) validates WCAG compliance for all 10 palettes. All 28 test cases pass with 85% code coverage.

```mermaid
graph TB
    subgraph "Test Files"
        A1[test.js<br/>198 lines] --> A2[Basic Integration]
        A3[test-comprehensive.js<br/>547 lines] --> A4[Full Component]
        A5[test-pptx-repair.js<br/>263 lines] --> A6[Repair Scenarios]
        A7[test-color-palettes.js<br/>254 lines] --> A8[WCAG Compliance]
    end
    
    subgraph "Coverage Areas"
        B1[PPTX Generation] -->|100%| B2[Core Features]
        B3[DOCX Generation] -->|100%| B4[Core Features]
        B5[XLSX Generation] -->|100%| B6[Core Features]
        B7[Pipeline] -->|100%| B8[Agent Flow]
        B9[Telemetry] -->|100%| B10[Metrics]
        B11[Audit] -->|100%| B12[Logging]
        B13[Rate Limiter] -->|100%| B14[Throttling]
    end
```

---

## Support and Community

| Channel | Link | Status |
|---------|------|--------|
| <i class="fas fa-bug"></i> **GitHub Issues** | [Report Bug](https://github.com/your-org/ms-office-js/issues) | Active |
| <i class="fas fa-comments"></i> **GitHub Discussions** | [Ask Question](https://github.com/your-org/ms-office-js/discussions) | Active |
| <i class="fas fa-envelope"></i> **Email** | support@ms-office-js.dev | Active |
| <i class="fab fa-discord"></i> **Discord** | [Join Server](https://discord.gg/ms-office-js) | Active |
| <i class="fab fa-twitter"></i> **Twitter** | [@msofficejs](https://twitter.com/msofficejs) | Active |

---

## License Information

This project is licensed under the Apache License 2.0, which permits commercial use, modification, and distribution. The full license text is available in the repository root.

```
Apache License 2.0

Copyright 2024-2026 MS Office JS Contributors

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

---

## Acknowledgments

| Contribution | Contributor | Date |
|--------------|-------------|------|
| Core Generators | MS Office Team | 2025-11 |
| MCP Server | AI Integration Team | 2025-12 |
| Security Hardening | Security Team | 2025-12 |
| Color Palettes | Design System Team | 2026-01 |
| PPTX Repair | QA Team | 2026-01 |

---

## Future Vision

The vision diagram below shows where the project is heading. The three pillars of the 2026 vision are: Default AI Document Engine (becoming the go-to tool for AI assistants), Enterprise Grade Platform (SOC2, multi-tenant, self-hosted), and Community Marketplace (shared patterns and templates). The key differentiators are native OOXML output (not images), QA-gated generation (not hope-based), self-hosted deployment (not cloud-locked), and MCP-native integration (not a website). Target markets include consulting, finance, healthcare, government, and education.

```mermaid
graph TB
    subgraph "2026 Vision"
        A1[Default AI<br/>Document Engine]
        A2[Enterprise<br/>Grade Platform]
        A3[Community<br/>Marketplace]
    end
    
    subgraph "Key Differentiators"
        B1[Native OOXML<br/>Not Images]
        B2[QA-Gated<br/>Not Hope-Based]
        B3[Self-Hosted<br/>Not Cloud-Locked]
        B4[MCP-Native<br/>Not Website]
    end
    
    subgraph "Target Markets"
        C1[Consulting]
        C2[Finance]
        C3[Healthcare]
        C4[Government]
        C5[Education]
    end
    
    A1 --> B1
    A1 --> B2
    A1 --> B3
    A1 --> B4
    
    B1 --> C1
    B1 --> C2
    B1 --> C3
    B1 --> C4
    B1 --> C5
```

---

<div align="center">

**Built with care by the MS Office JS Team**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/your-org/ms-office-js)
[![npm](https://img.shields.io/badge/npm-10000-brightgreen?style=for-the-badge&logo=npm&logoColor=white)](https://www.npmjs.com/package/ms-office-js)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/ms-office-js)
[![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://twitter.com/msofficejs)

---

*Last updated: January 2026 - Version 2.0.0*

</div>