# MCP Server

## Model Context Protocol Integration

MS Office JS implements the Model Context Protocol (MCP) 2026-07-28 specification, enabling AI assistants to generate Microsoft Office documents through a standardized interface. The MCP server runs on port 3001 and communicates via Streamable HTTP transport with JSON-RPC 2.0 messages.

---

## Overview

The diagram below shows how MS Office JS connects to the AI ecosystem. AI assistants (Microsoft Copilot, Claude Desktop, ChatGPT, Cursor IDE) connect to the MCP server via the Streamable HTTP transport. The MCP server exposes 4 tools, 2 resources, and 3 prompts. Each tool call flows through the protocol handler, tool executor, and ultimately to the document generators (PptxGenerator, DocxGenerator, XlsxGenerator), the PPTX repair engine, or the color palette system.

```mermaid
graph TB
    subgraph "AI Assistants"
        A1[Microsoft Copilot]
        A2[Claude Desktop]
        A3[ChatGPT]
        A4[Cursor IDE]
    end
    
    subgraph "MCP Server"
        B1[Transport Layer]
        B2[Protocol Handler]
        B3[Tool Executor]
        B4[Resource Provider]
        B5[Prompt Manager]
    end
    
    subgraph "Document Generation"
        C1[PPTX Generator]
        C2[DOCX Generator]
        C3[XLSX Generator]
        C4[PPTX Repair]
        C5[Color Palettes]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    
    B1 --> B2
    B2 --> B3
    B2 --> B4
    B2 --> B5
    
    B3 --> C1
    B3 --> C2
    B3 --> C3
    B3 --> C4
    B3 --> C5
```

---

## Transport

### Streamable HTTP

The MCP server uses Streamable HTTP transport, which is the recommended transport for the 2026-07-28 specification. Clients send JSON-RPC requests via HTTP POST to the `/mcp` endpoint. The server processes each request and returns the JSON-RPC response. This transport supports both single requests and streaming responses.

```mermaid
graph TB
    subgraph "Client"
        A1[HTTP Client]
        A2[JSON-RPC Request]
    end
    
    subgraph "Server"
        B1[Port 3001]
        B2[Stream Parser]
        B3[Protocol Handler]
    end
    
    A1 --> A2
    A2 --> B1
    B1 --> B2
    B2 --> B3
```

### Connection

To connect to the MCP server, send an initialize request. This establishes the session and negotiates capabilities. The server responds with its supported tools, resources, and prompts.

```bash
# Connect via HTTP
curl -X POST http://localhost:3001/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"initialize","params":{},"id":1}'
```

---

## Tools

The MCP server exposes 4 tools that AI assistants can call. Each tool performs a specific document operation and returns the result as a JSON-RPC response.

### 1. generate_document

The `generate_document` tool creates a Microsoft Office document from a structured request. It accepts a document type (pptx, docx, xlsx), a title, and content. The tool validates the input, selects the appropriate generator, runs the document pipeline, and returns the generated file as a base64-encoded blob.

```mermaid
graph TB
    subgraph "Input"
        A1[type: pptx|docx|xlsx]
        A2[title: string]
        A3[content: object]
    end
    
    subgraph "Processing"
        B1[Validation]
        B2[Template Selection]
        B3[Content Processing]
        B4[Document Generation]
        B5[Quality Check]
    end
    
    subgraph "Output"
        C1[document: base64]
        C2[metadata: object]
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
```

**Request:**

This example generates a 2-slide PowerPoint presentation. The first slide is a title slide with "Q4 2025 Results". The second slide contains a table with key metrics (Revenue, Profit, Customers) comparing Q3 and Q4 values.

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "generate_document",
    "arguments": {
      "type": "pptx",
      "title": "Quarterly Report",
      "content": {
        "slides": [
          {
            "title": "Q4 2025 Results",
            "content": "Strong performance across all segments"
          },
          {
            "title": "Key Metrics",
            "table": {
              "headers": ["Metric", "Value"],
              "rows": [
                ["Revenue", "$10.2M"],
                ["Profit", "$2.1M"]
              ]
            }
          }
        ]
      }
    }
  },
  "id": 1
}
```

**Response:**

The response includes the generated document as a base64-encoded blob in the `resource` object. The `metadata` field contains the document ID, filename, size, and slide count. The AI assistant can save the blob to a file or present it to the user.

```json
{
  "jsonrpc": "2.0",
  "result": {
    "content": [
      {
        "type": "resource",
        "resource": {
          "uri": "file:///output/quarterly-report.pptx",
          "mimeType": "application/vnd.openxmlformats-officedocument.presentationml.presentation",
          "blob": "base64-encoded-data..."
        }
      }
    ],
    "metadata": {
      "id": "pptx-abc123",
      "filename": "quarterly-report.pptx",
      "size": 125000,
      "slides": 2
    }
  },
  "id": 1
}
```

---

### 2. repair_pptx

The `repair_pptx` tool repairs a PowerPoint file using the PPTX repair engine. It accepts a file path and a repair level. The "auto" level runs all 11 fix types (shape presets, chart labels, table structure, image formats, font fallback, etc.). The "quick" level runs only the most common fixes. The tool returns the repaired file and a list of repairs performed.

```mermaid
graph TB
    subgraph "Input"
        A1[filePath: string]
        A2[repairLevel: auto|quick|none]
    end
    
    subgraph "Processing"
        B1[Validation]
        B2[Issue Detection]
        B3[Auto-Repair]
        B4[Quick Repair]
        B5[Quality Check]
    end
    
    subgraph "Output"
        C1[repaired: base64]
        C2[repairs: array]
    end
    
    A1 --> B1
    A2 --> B1
    
    B1 --> B2
    B2 --> B3
    B2 --> B4
    B3 --> B5
    B4 --> B5
    
    B5 --> C1
    B5 --> C2
```

**Request:**

This example repairs a presentation file using the "auto" repair level. The tool will detect and fix all known issues, including shape preset mismatches, missing chart labels, and table structure problems.

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "repair_pptx",
    "arguments": {
      "filePath": "/input/presentation.pptx",
      "repairLevel": "auto"
    }
  },
  "id": 2
}
```

**Response:**

The response includes the repaired file as a base64-encoded blob. The `repairs` array lists each fix applied, with its type, description, and severity level (warning or info). The `originalSize` and `repairedSize` fields show the file size before and after repair.

```json
{
  "jsonrpc": "2.0",
  "result": {
    "content": [
      {
        "type": "resource",
        "resource": {
          "uri": "file:///output/repaired.pptx",
          "mimeType": "application/vnd.openxmlformats-officedocument.presentationml.presentation",
          "blob": "base64-encoded-data..."
        }
      }
    ],
    "metadata": {
      "repairs": [
        {
          "type": "shape_preset",
          "description": "Fixed 3 shape presets",
          "severity": "warning"
        },
        {
          "type": "chart_label",
          "description": "Added missing chart labels",
          "severity": "info"
        }
      ],
      "originalSize": 125000,
      "repairedSize": 128000
    }
  },
  "id": 2
}
```

---

### 3. validate_pptx

The `validate_pptx` tool validates a PowerPoint file against 63 OOXML presets. It checks shape presets, chart labels, table structure, image formats, and font embedding. The response includes the validation result, total checks, passed count, failed count, and any warnings. A document is considered valid when all checks pass with zero failures.

```mermaid
graph TB
    subgraph "Input"
        A1[filePath: string]
    end
    
    subgraph "Processing"
        B1[OOXML Validation]
        B2[Shape Checks]
        B3[Chart Checks]
        B4[Table Checks]
    end
    
    subgraph "Output"
        C1[valid: boolean]
        C2[checks: number]
        C3[passed: number]
        C4[failed: number]
        C5[warnings: array]
    end
    
    A1 --> B1
    B1 --> B2
    B1 --> B3
    B1 --> B4
    
    B2 --> C1
    B3 --> C1
    B4 --> C1
```

**Request:**

This example validates a presentation file. The tool runs all 63 checks and returns the result. If any checks fail, the `valid` field will be false and the `failed` count will be greater than zero.

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "validate_pptx",
    "arguments": {
      "filePath": "/input/presentation.pptx"
    }
  },
  "id": 3
}
```

**Response:**

The response confirms the validation passed with all 63 checks. The `warnings` array contains non-critical issues that do not affect the document's validity but may impact rendering in some viewers.

```json
{
  "jsonrpc": "2.0",
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Validation passed with 63 checks"
      }
    ],
    "metadata": {
      "valid": true,
      "checks": 63,
      "passed": 63,
      "failed": 0,
      "warnings": 2
    }
  },
  "id": 3
}
```

---

### 4. get_color_palette

The `get_color_palette` tool returns a specific WCAG-compliant color palette by name. The palette includes primary, secondary, accent, background, text, and muted colors, along with contrast ratios for each color pair. All 10 palettes enforce WCAG 2.1 AA compliance with a minimum 4.5:1 contrast ratio and are colorblind-safe.

```mermaid
graph TB
    subgraph "Input"
        A1[name: string]
    end
    
    subgraph "Processing"
        B1[Palette Lookup]
        B2[WCAG Validation]
        B3[Contrast Check]
    end
    
    subgraph "Output"
        C1[palette: object]
        C2[contrast: object]
    end
    
    A1 --> B1
    B1 --> B2
    B2 --> B3
    
    B3 --> C1
    B3 --> C2
```

**Request:**

This example fetches the Corporate Navy palette. The palette name must match one of the 10 available palettes (corporate-navy, modern-teal, dark-executive, forest-green, warm-neutral, deep-purple, slate-copper, soft-sage, midnight-blue, coral-minimal).

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "get_color_palette",
    "arguments": {
      "name": "corporate-navy"
    }
  },
  "id": 4
}
```

**Response:**

The response includes the full palette with hex color values for each role (primary, secondary, accent, background, text, muted). The `contrast` object shows the contrast ratio between key color pairs. The `wcag` field confirms AA compliance. The `colorblind` field confirms the palette is safe for colorblind users.

```json
{
  "jsonrpc": "2.0",
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Corporate Navy palette with WCAG AA compliance"
      }
    ],
    "metadata": {
      "name": "Corporate Navy",
      "primary": "#1B365D",
      "secondary": "#4A7C9B",
      "accent": "#F4A460",
      "background": "#FFFFFF",
      "text": "#1B365D",
      "contrast": {
        "primaryBackground": 8.5,
        "textBackground": 12.2
      },
      "wcag": "AA",
      "colorblind": "safe"
    }
  },
  "id": 4
}
```

---

## Resources

The MCP server exposes 2 resources that AI assistants can read to discover available options.

### 1. palettes

The `palettes` resource returns all available color palettes. Use this resource to discover which palettes are available before calling the `get_color_palette` tool. The response includes each palette's name, slug, WCAG compliance level, and colorblind safety status.

**Request:**

```json
{
  "jsonrpc": "2.0",
  "method": "resources/read",
  "params": {
    "uri": "ms-office://palettes"
  },
  "id": 5
}
```

**Response:**

```json
{
  "jsonrpc": "2.0",
  "result": {
    "contents": [
      {
        "uri": "ms-office://palettes",
        "mimeType": "application/json",
        "text": "{\"palettes\":[{\"name\":\"Corporate Navy\",\"slug\":\"corporate-navy\",\"wcag\":\"AA\"},{\"name\":\"Modern Teal\",\"slug\":\"modern-teal\",\"wcag\":\"AA\"}]}"
      }
    ]
  },
  "id": 5
}
```

---

### 2. templates

The `templates` resource returns available document templates. Each template defines a document type (pptx, docx, xlsx) and an associated Design DNA archetype. Use this resource to discover which templates are available before calling the `generate_document` tool.

**Request:**

```json
{
  "jsonrpc": "2.0",
  "method": "resources/read",
  "params": {
    "uri": "ms-office://templates"
  },
  "id": 6
}
```

**Response:**

```json
{
  "jsonrpc": "2.0",
  "result": {
    "contents": [
      {
        "uri": "ms-office://templates",
        "mimeType": "application/json",
        "text": "{\"templates\":[{\"name\":\"Corporate Report\",\"type\":\"pptx\",\"archetype\":\"corporate-navy\"},{\"name\":\"Academic Paper\",\"type\":\"docx\",\"archetype\":\"academic\"}]}"
      }
    ]
  },
  "id": 6
}
```

---

## Prompts

The MCP server exposes 3 prompts that help AI assistants generate well-structured documents. Each prompt accepts arguments (topic, audience, style, etc.) and returns a message array that guides the document creation process.

### 1. create_presentation

The `create_presentation` prompt generates a message for creating a PowerPoint presentation. It accepts a topic, audience, and style argument. The response includes a description and a message array with the user's request formatted for the AI assistant.

**Request:**

This example generates a prompt for creating a quarterly sales report presentation for the executive team using the Corporate Navy style.

```json
{
  "jsonrpc": "2.0",
  "method": "prompts/get",
  "params": {
    "name": "create_presentation",
    "arguments": {
      "topic": "Quarterly Sales Report",
      "audience": "Executive Team",
      "style": "corporate-navy"
    }
  },
  "id": 7
}
```

**Response:**

```json
{
  "jsonrpc": "2.0",
  "result": {
    "description": "Prompt for creating a quarterly sales report presentation",
    "messages": [
      {
        "role": "user",
        "content": {
          "type": "text",
          "text": "Create a professional quarterly sales report presentation for the executive team using the Corporate Navy style. Include title slide, revenue overview, key metrics table, and conclusion."
        }
      }
    ]
  },
  "id": 7
}
```

---

### 2. create_document

The `create_document` prompt generates a message for creating a Word document. It accepts a document type, topic, and array of section headings. The response includes a message that guides the AI assistant through creating a well-structured document.

**Request:**

This example generates a prompt for creating a project proposal document with 4 sections.

```json
{
  "jsonrpc": "2.0",
  "method": "prompts/get",
  "params": {
    "name": "create_document",
    "arguments": {
      "type": "proposal",
      "topic": "Project Alpha",
      "sections": ["Executive Summary", "Background", "Objectives", "Timeline"]
    }
  },
  "id": 8
}
```

**Response:**

```json
{
  "jsonrpc": "2.0",
  "result": {
    "description": "Prompt for creating a project proposal document",
    "messages": [
      {
        "role": "user",
        "content": {
          "type": "text",
          "text": "Create a professional project proposal document for Project Alpha with the following sections: Executive Summary, Background, Objectives, and Timeline."
        }
      }
    ]
  },
  "id": 8
}
```

---

### 3. create_spreadsheet

The `create_spreadsheet` prompt generates a message for creating an Excel spreadsheet. It accepts a spreadsheet type, period, and array of sheet names. The response includes a message that guides the AI assistant through creating a well-structured spreadsheet with proper formulas and formatting.

**Request:**

This example generates a prompt for creating a Q4 2025 financial spreadsheet with 3 sheets.

```json
{
  "jsonrpc": "2.0",
  "method": "prompts/get",
  "params": {
    "name": "create_spreadsheet",
    "arguments": {
      "type": "financial",
      "period": "Q4 2025",
      "sheets": ["Revenue", "Expenses", "Summary"]
    }
  },
  "id": 9
}
```

**Response:**

```json
{
  "jsonrpc": "2.0",
  "result": {
    "description": "Prompt for creating a financial spreadsheet",
    "messages": [
      {
        "role": "user",
        "content": {
          "type": "text",
          "text": "Create a Q4 2025 financial spreadsheet with three sheets: Revenue, Expenses, and Summary. Include proper formatting and formulas."
        }
      }
    ]
  },
  "id": 9
}
```

---

## Integration Examples

### Claude Desktop

To connect MS Office JS to Claude Desktop, add the following configuration to your `claude_desktop_config.json` file. The `url` points to the MCP server endpoint on port 3001. The `transport` must be set to `streamable-http`.

```json
{
  "mcpServers": {
    "ms-office-js": {
      "url": "http://localhost:3001/mcp",
      "transport": "streamable-http"
    }
  }
}
```

### Cursor IDE

To connect MS Office JS to Cursor IDE, add the server configuration to your `settings.json` file. The configuration format is similar to Claude Desktop but uses the Cursor-specific `mcp.servers` key.

```json
{
  "mcp.servers": {
    "ms-office-js": {
      "url": "http://localhost:3001/mcp",
      "transport": "streamable-http"
    }
  }
}
```

### Custom Integration

To integrate MS Office JS into your own application, use the official MCP SDK. This JavaScript example creates a client, connects via Streamable HTTP transport, lists available tools, and calls the `generate_document` tool to create a PowerPoint presentation.

```javascript
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';

const client = new Client({
  name: 'my-app',
  version: '1.0.0'
});

const transport = new StreamableHTTPClientTransport(
  new URL('http://localhost:3001/mcp')
);

await client.connect(transport);

// List tools
const tools = await client.listTools();

// Call tool
const result = await client.callTool({
  name: 'generate_document',
  arguments: {
    type: 'pptx',
    title: 'My Presentation',
    content: { slides: [{ title: 'Hello' }] }
  }
});
```

---

## Error Handling

### Tool Errors

When a tool call fails, the MCP server returns a JSON-RPC error response. The error code `-32602` indicates invalid tool arguments. The `data` field contains the tool name and validation details showing which field failed and why.

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32602,
    "message": "Invalid tool arguments",
    "data": {
      "tool": "generate_document",
      "validation": {
        "field": "type",
        "reason": "must be pptx, docx, or xlsx"
      }
    }
  },
  "id": 1
}
```

### Resource Errors

When a resource URI is not found, the MCP server returns a JSON-RPC error response. The error code `-32601` indicates the resource was not found. The `data` field contains the URI that was requested.

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32601,
    "message": "Resource not found",
    "data": {
      "uri": "ms-office://unknown"
    }
  },
  "id": 1
}
```

---

## Security

### Authentication

MCP requests require authentication. Pass an API key via the `X-API-Key` header, or a JWT token via the `Authorization: Bearer <token>` header. Both methods are configured via the `AUTH_MODE` environment variable.

### Rate Limiting

MCP requests are rate-limited per IP address. The rate limiter uses a sliding window algorithm with three tiers. Free tier allows 100 requests per minute. Basic tier allows 1,000 requests per minute. Pro tier allows 10,000 requests per minute. Enterprise tier has no limits.

| Tier | Requests | Window |
|------|----------|--------|
| Free | 100 | 1 minute |
| Basic | 1,000 | 1 minute |
| Pro | 10,000 | 1 minute |

---

## Monitoring

### Metrics

The MCP server exposes Prometheus metrics at the `/metrics` endpoint. The available metrics track total requests, request duration, tool call counts, and error rates. Use these metrics to monitor MCP server health and usage patterns.

```http
GET /metrics
```

Available metrics:

- `mcp_requests_total`: Total MCP requests
- `mcp_request_duration_seconds`: Request duration
- `mcp_tool_calls_total`: Total tool calls
- `mcp_errors_total`: Total errors

### Health Check

The MCP server shares the same health check endpoint as the REST API. Use this to verify the MCP server is running and healthy.

```http
GET /api/health
```

---

## Future Enhancements

The MCP server will be enhanced in three phases. Phase 2 adds the LLM Content Layer (provider-agnostic interface for OpenAI, Anthropic, Azure, and local models), the Design DNA System (12 archetypes with token resolution), and AI Image Generation. Phase 3 adds the Web Editor UI (React frontend with live preview), Brand Kits (multi-tenant org-level DNA), and Import/Redesign (PPTX ingest via python-pptx). Phase 4 adds Docker/Kubernetes deployment, SaaS multi-tenancy with OIDC and SOC2, and MCP Registry listing for one-click install from Claude Desktop, Copilot, Cursor, and ChatGPT.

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
