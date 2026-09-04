# Copilot Plugin

## Microsoft Office Integration

MS Office JS provides a Copilot plugin for Microsoft Office applications, enabling natural language document generation directly within PowerPoint, Word, and Excel. The plugin translates user requests into API calls and returns generated documents that open natively in Office.

---

## Overview

The diagram below shows the integration flow between Microsoft Office applications and MS Office JS. The user types a natural language request in PowerPoint, Word, or Excel. The Copilot plugin processes the request through the Natural Language Interface, generates the document via the Document Generation layer, and provides Content Suggestions. The generated document is returned as a native OOXML file that opens directly in the Office application.

```mermaid
graph TB
    subgraph "Microsoft Office"
        A1[PowerPoint]
        A2[Word]
        A3[Excel]
    end
    
    subgraph "Copilot Plugin"
        B1[Natural Language Interface]
        B2[Document Generation]
        B3[Content Suggestions]
    end
    
    subgraph "MS Office JS"
        C1[REST API]
        C2[MCP Server]
        C3[Document Pipeline]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    
    B1 --> B2
    B1 --> B3
    
    B2 --> C1
    B2 --> C2
    
    C1 --> C3
    C2 --> C3
```

---

## Installation

### Prerequisites

Before installing the Copilot plugin, ensure you have Microsoft Office 365 or later, Copilot enabled in your organization, and the MS Office JS server running on port 3000. The plugin communicates with the server via HTTP, so the server must be accessible from the machine running Office.

### Configuration

Add the following configuration to your Copilot plugin settings. The `endpoint` points to the MS Office JS REST API on port 3000. The `auth` section configures API key authentication. Replace `your-api-key` with the actual API key from your `.env` file.

```json
{
  "plugins": {
    "ms-office-js": {
      "endpoint": "http://localhost:3000",
      "auth": {
        "type": "api-key",
        "key": "your-api-key"
      }
    }
  }
}
```

---

## Functions

The Copilot plugin exposes 3 functions that AI assistants can call. Each function generates a specific document type and returns the file path and preview URL.

### 1. create_presentation

The `create_presentation` function creates a PowerPoint presentation from a natural language request. It accepts a topic, audience, and style. The function analyzes the request, selects an appropriate template, generates content, and produces a `.pptx` file.

```mermaid
graph TB
    subgraph "Input"
        A1[Natural Language Request]
        A2[Template Selection]
    end
    
    subgraph "Processing"
        B1[Intent Analysis]
        B2[Content Generation]
        B3[Layout Selection]
        B4[Document Generation]
    end
    
    subgraph "Output"
        C1[.pptx File]
        C2[Preview]
    end
    
    A1 --> B1
    A2 --> B1
    
    B1 --> B2
    B2 --> B3
    B3 --> B4
    
    B4 --> C1
    B4 --> C2
```

**Request:**

This example creates a quarterly sales report presentation for the executive team using the Corporate Navy style. The function will generate approximately 10 slides covering revenue, metrics, and conclusions.

```json
{
  "function": "create_presentation",
  "parameters": {
    "topic": "Quarterly Sales Report",
    "audience": "Executive Team",
    "style": "corporate-navy",
    "slides": 10
  }
}
```

**Response:**

The response includes the document ID, filename, preview URL (for viewing in a browser), and slide count. The preview URL is optional and requires the web editor to be running.

```json
{
  "success": true,
  "data": {
    "id": "pptx-abc123",
    "filename": "quarterly-sales-report.pptx",
    "preview": "https://localhost:3000/preview/pptx-abc123",
    "slides": 10
  }
}
```

---

### 2. create_document

The `create_document` function creates a Word document from a natural language request. It accepts a document type (proposal, report, memo, etc.), a topic, and an array of section headings. The function generates content for each section and produces a `.docx` file.

```mermaid
graph TB
    subgraph "Input"
        A1[Natural Language Request]
        A2[Document Type]
    end
    
    subgraph "Processing"
        B1[Structure Analysis]
        B2[Content Generation]
        B3[Formatting Application]
        B4[Document Generation]
    end
    
    subgraph "Output"
        C1[.docx File]
        C2[Preview]
    end
    
    A1 --> B1
    A2 --> B1
    
    B1 --> B2
    B2 --> B3
    B3 --> B4
    
    B4 --> C1
    B4 --> C2
```

**Request:**

This example creates a project proposal document for Project Alpha with 4 sections. The function will generate content for each section based on the topic and document type.

```json
{
  "function": "create_document",
  "parameters": {
    "type": "proposal",
    "topic": "Project Alpha",
    "sections": ["Executive Summary", "Background", "Objectives", "Timeline"]
  }
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "docx-def456",
    "filename": "project-alpha-proposal.docx",
    "preview": "https://localhost:3000/preview/docx-def456",
    "sections": 4
  }
}
```

---

### 3. create_spreadsheet

The `create_spreadsheet` function creates an Excel spreadsheet from a natural language request. It accepts a spreadsheet type (financial, inventory, tracking, etc.), a period, and an array of sheet names. The function generates data, formulas, and formatting for each sheet and produces an `.xlsx` file.

```mermaid
graph TB
    subgraph "Input"
        A1[Natural Language Request]
        A2[Data Structure]
    end
    
    subgraph "Processing"
        B1[Data Analysis]
        B2[Structure Design]
        B3[Formula Generation]
        B4[Spreadsheet Generation]
    end
    
    subgraph "Output"
        C1[.xlsx File]
        C2[Preview]
    end
    
    A1 --> B1
    A2 --> B1
    
    B1 --> B2
    B2 --> B3
    B3 --> B4
    
    B4 --> C1
    B4 --> C2
```

**Request:**

This example creates a Q4 2025 financial spreadsheet with 3 sheets. The function will generate Revenue, Expenses, and Summary sheets with appropriate data, formulas, and formatting.

```json
{
  "function": "create_spreadsheet",
  "parameters": {
    "type": "financial",
    "period": "Q4 2025",
    "sheets": ["Revenue", "Expenses", "Summary"]
  }
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "xlsx-ghi789",
    "filename": "q4-2025-financial.xlsx",
    "preview": "https://localhost:3000/preview/xlsx-ghi789",
    "sheets": 3
  }
}
```

---

## Usage Examples

### PowerPoint

The example below shows a typical PowerPoint workflow. The user asks Copilot to create a presentation about Q4 sales results. Copilot selects the Corporate Navy template, generates 5 slides (title, revenue overview, key metrics, regional breakdown, conclusion), and returns the `.pptx` file.

```markdown
**User**: Create a presentation about our Q4 sales results for the executive team.

**Copilot**: I'll create a professional presentation using the Corporate Navy style.

**Result**: 
- Title slide with Q4 2025 Results
- Revenue overview slide
- Key metrics table
- Regional breakdown
- Conclusion and next steps
```

### Word

The example below shows a typical Word workflow. The user asks Copilot to write a project proposal. Copilot selects the academic template, generates 6 sections (Executive Summary, Background, Objectives, Market Expansion, Cost Optimization, Timeline), and returns the `.docx` file.

```markdown
**User**: Write a project proposal for Project Alpha with sections on background, objectives, and timeline.

**Copilot**: I'll create a comprehensive project proposal document.

**Result**:
- Executive Summary
- Background
- Objectives
- Timeline with phases
- Resource requirements
```

### Excel

The example below shows a typical Excel workflow. The user asks Copilot to create a financial spreadsheet. Copilot generates 3 sheets (Revenue with monthly data, Expenses with categories, Summary with totals), applies currency formatting and formulas, and returns the `.xlsx` file.

```markdown
**User**: Create a financial spreadsheet for Q4 2025 with revenue, expenses, and summary sheets.

**Copilot**: I'll create a financial spreadsheet with proper formulas and formatting.

**Result**:
- Revenue sheet with monthly data
- Expenses sheet with categories
- Summary sheet with totals and calculations
```

---

## Features

### Template Selection

The diagram below shows the 5 available templates and their properties. Each template defines a color palette, typography rules, and layout styles. Corporate Navy uses navy blue and gold. Modern Teal uses teal and white. Dark Executive uses dark gray and silver. Academic uses black and white. Minimalist uses light gray and white.

```mermaid
graph TB
    subgraph "Available Templates"
        A1[Corporate Navy]
        A2[Modern Teal]
        A3[Dark Executive]
        A4[Academic]
        A5[Minimalist]
    end
    
    subgraph "Template Properties"
        B1[Color Palette]
        B2[Typography]
        B3[Layout Styles]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    A5 --> B1
    
    A1 --> B2
    A2 --> B2
    A3 --> B2
    A4 --> B2
    A5 --> B2
    
    A1 --> B3
    A2 --> B3
    A3 --> B3
    A4 --> B3
    A5 --> B3
```

### Content Suggestions

The diagram below shows how content suggestions are generated. The input includes the topic, audience, and style. The suggestion engine analyzes these inputs and recommends slide structure (which layouts to use), content points (what text and data to include), and visual elements (which charts, tables, and images to add). The output is a complete presentation that matches the user's intent.

```mermaid
graph TB
    subgraph "Input"
        A1[Topic]
        A2[Audience]
        A3[Style]
    end
    
    subgraph "Suggestions"
        B1[Slide Structure]
        B2[Content Points]
        B3[Visual Elements]
    end
    
    subgraph "Output"
        C1[Complete Presentation]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    
    A1 --> B2
    A2 --> B2
    
    A1 --> B3
    A3 --> B3
    
    B1 --> C1
    B2 --> C1
    B3 --> C1
```

---

## Configuration

### Plugin Settings

The JSON configuration below controls the Copilot plugin behavior. The `endpoint` points to the MS Office JS REST API. The `auth` section configures authentication. The `defaults` section sets default template, language, and timezone. The `features` section toggles auto-repair, output validation, and speaker notes.

```json
{
  "ms-office-js": {
    "endpoint": "http://localhost:3000",
    "auth": {
      "type": "api-key",
      "key": "your-api-key"
    },
    "defaults": {
      "template": "corporate-navy",
      "language": "en-US",
      "timezone": "America/New_York"
    },
    "features": {
      "autoRepair": true,
      "validateOutput": true,
      "includeSpeakerNotes": true
    }
  }
}
```

### Environment Variables

Set these environment variables to configure the plugin. `COPILOT_PLUGIN_ENABLED` toggles the plugin on or off. `COPILOT_ENDPOINT` points to the REST API. `COPILOT_API_KEY` authenticates requests. The `COPILOT_DEFAULT_*` variables set defaults for template, language, and timezone. The `COPILOT_*` feature flags toggle auto-repair, output validation, and speaker notes.

```bash
# Plugin Configuration
COPILOT_PLUGIN_ENABLED=true
COPILOT_ENDPOINT=http://localhost:3000
COPILOT_API_KEY=your-api-key

# Default Settings
COPILOT_DEFAULT_TEMPLATE=corporate-navy
COPILOT_DEFAULT_LANGUAGE=en-US
COPILOT_DEFAULT_TIMEZONE=America/New_York

# Feature Flags
COPILOT_AUTO_REPAIR=true
COPILOT_VALIDATE_OUTPUT=true
COPILOT_INCLUDE_SPEAKER_NOTES=true
```

---

## Security

### Authentication

The diagram below shows the authentication flow. The user sends a request to Copilot. Copilot forwards the request to the plugin with the API key. The plugin validates the API key against the database. If valid, the document is generated. If invalid, a 401 Unauthorized response is returned.

```mermaid
graph TB
    subgraph "Authentication Flow"
        A1[User Request]
        A2[Copilot Plugin]
        A3[API Key Validation]
        A4[Document Generation]
    end
    
    A1 --> A2
    A2 --> A3
    A3 --> A4
```

### Rate Limiting

The plugin enforces rate limits per API key. The free tier allows 100 requests per minute. The basic tier allows 1,000 requests per minute. The pro tier allows 10,000 requests per minute. When the limit is exceeded, the plugin returns a 429 status code with a `Retry-After` header.

| Tier | Requests | Window |
|------|----------|--------|
| Free | 100 | 1 minute |
| Basic | 1,000 | 1 minute |
| Pro | 10,000 | 1 minute |

---

## Troubleshooting

### Common Issues

#### Plugin Not Connecting

If the plugin cannot connect to the server, verify the following. First, check that the server is running by visiting `http://localhost:3000/api/health`. Second, verify the API key is valid by checking the `.env` file. Third, check network connectivity if the server is on a different machine.

#### Document Generation Failed

If document generation fails, check the request format (all required fields must be present), verify the template name exists in the available templates list, and review the server logs for detailed error messages.

#### Slow Response

If responses are slow, check server resources (CPU, memory), reduce document complexity (fewer slides, simpler charts), and optimize network latency (run the server on the same machine as Office).

---

## Future Enhancements

The Copilot plugin will be enhanced in three phases. Phase 2 adds the LLM Content Layer (provider-agnostic interface for content generation), the Design DNA System (12 archetypes with token resolution), and AI Image Generation (embedded images in documents). Phase 3 adds the Web Editor UI (React frontend with live preview), Brand Kits (multi-tenant org-level DNA), and Import/Redesign (PPTX ingest via python-pptx). Phase 4 adds Docker/Kubernetes deployment, SaaS multi-tenancy with OIDC and SOC2, and MCP Registry listing for one-click install from Claude Desktop, Copilot, Cursor, and ChatGPT.

### Phase 2: Intelligence

- LLM Content Generation
- Design DNA System
- AI Image Generation

### Phase 3: Product

- Web Editor UI
- Brand Kits
- Import/Redesign

### Phase 4: Scale

- Docker/K8s Deployment
- SaaS Multi-Tenancy
- MCP Registry Listing
