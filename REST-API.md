# REST API

## HTTP Endpoints and Request/Response

MS Office JS provides a comprehensive REST API for document generation, validation, and management. The API follows RESTful conventions, uses JSON for request and response bodies, and supports API key and JWT authentication.

---

## Base URLs

The system exposes three network endpoints. The REST API on port 3000 is the primary interface for document generation. The MCP server on port 3001 is for AI assistant integration. The metrics endpoint on port 9090 serves Prometheus metrics for monitoring.

| Service | URL | Port |
|---------|-----|------|
| **REST API** | http://localhost:3000 | 3000 |
| **MCP Server** | http://localhost:3001 | 3001 |
| **Metrics** | http://localhost:9090 | 9090 |

---

## Authentication

The API supports two authentication methods. API key authentication uses the `X-API-Key` header with a SHA-256 hashed key stored in the database. JWT authentication uses the `Authorization: Bearer` header with tokens validated against JWKS keys. Both methods are configured via the `AUTH_MODE` environment variable.

```mermaid
graph TB
    subgraph "API Key"
        A1[X-API-Key Header]
        A2[SHA-256 Hash]
        A3[Database Lookup]
    end
    
    subgraph "JWT"
        B1[Authorization Header]
        B2[Bearer Token]
        B3[JWKS Validation]
    end
    
    A1 --> A2 --> A3
    B1 --> B2 --> B3
```

### API Key Authentication

Pass your API key in the `X-API-Key` header. The server hashes the key with SHA-256 and looks it up in the database. If found, the request proceeds. If not, a 401 Unauthorized response is returned.

```bash
curl -H "X-API-Key: your-api-key" http://localhost:3000/api/health
```

### JWT Authentication

Pass a valid JWT token in the `Authorization: Bearer` header. The server validates the token signature against JWKS keys, checks expiration, and verifies the issuer. If valid, the request proceeds.

```bash
curl -H "Authorization: Bearer your-jwt-token" http://localhost:3000/api/health
```

---

## Rate Limiting

The rate limiter uses a sliding window algorithm. It tracks the number of requests per IP address within a time window. When the limit is exceeded, the server returns a 429 status code with a `Retry-After` header. The limiter supports four tiers with different limits.

```mermaid
graph TB
    subgraph "Sliding Window"
        A1[Request Count]
        A2[Time Window]
        A3[Per-IP Tracking]
    end
    
    subgraph "Tiers"
        B1[Free: 100/min]
        B2[Basic: 1,000/min]
        B3[Pro: 10,000/min]
        B4[Enterprise: Unlimited]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    
    B1 --> C1[Rate Limited]
    B2 --> C1
    B3 --> C1
    B4 --> C2[No Limit]
```

### Rate Limit Headers

Every response includes these three headers. `X-RateLimit-Limit` shows the maximum requests allowed in the current window. `X-RateLimit-Remaining` shows how many requests are left. `X-RateLimit-Reset` shows the Unix timestamp when the window resets.

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1641234567
```

### Rate Limit Response

When the rate limit is exceeded, the server returns this JSON error response with a 429 status code. The `retryAfter` field tells the client how many seconds to wait before retrying.

```json
{
  "error": "Rate limit exceeded",
  "message": "Too many requests, please try again later",
  "retryAfter": 30
}
```

---

## Endpoints

### Health Check

Returns the current status of the server and its dependent services. Use this endpoint to verify the server is running and healthy. The response includes the server version, uptime in seconds, and the status of each service.

```http
GET /api/health
```

**Response:**

```json
{
  "status": "healthy",
  "version": "2.0.0",
  "uptime": 12345,
  "services": {
    "api": "running",
    "mcp": "running",
    "python": "optional"
  }
}
```

---

### PowerPoint Generation

#### Create Presentation

Creates a new PowerPoint presentation from a JSON payload. The request defines the title, author, optional template name, and an array of slides. Each slide has a title, layout type, and content. Supported layouts include "title", "content", "table", and "chart". The response includes the generated file path, size, and slide count.

```http
POST /api/pptx/create
```

**Request:**

This example creates a 3-slide quarterly report. The first slide is a title slide, the second is a content slide with speaker notes, and the third is a table slide with financial metrics.

```json
{
  "title": "Quarterly Report",
  "author": "Finance Team",
  "template": "corporate-navy",
  "slides": [
    {
      "title": "Q4 2025 Results",
      "layout": "title",
      "content": "Strong performance across all segments"
    },
    {
      "title": "Revenue Overview",
      "layout": "content",
      "content": "Total revenue: $10.2M (+15% YoY)",
      "speakerNotes": "Please refer to the detailed breakdown on the next slide"
    },
    {
      "title": "Key Metrics",
      "layout": "table",
      "data": {
        "headers": ["Metric", "Q3", "Q4", "Change"],
        "rows": [
          ["Revenue", "$8.9M", "$10.2M", "+15%"],
          ["Profit", "$1.8M", "$2.1M", "+17%"],
          ["Customers", "1,200", "1,450", "+21%"]
        ]
      }
    }
  ]
}
```

**Response:**

The response confirms the document was created successfully. The `id` field is a unique identifier for the generated document. The `path` field is the absolute path to the `.pptx` file on the server.

```json
{
  "success": true,
  "data": {
    "id": "pptx-abc123",
    "filename": "quarterly-report.pptx",
    "path": "/output/quarterly-report.pptx",
    "size": 125000,
    "slides": 3,
    "createdAt": "2026-01-15T10:30:00Z"
  }
}
```

---

#### Create Presentation with Chart

Creates a PowerPoint presentation with a chart slide. The chart object defines the chart type (bar, line, pie, doughnut, scatter, area), data labels (x-axis categories), and data series (y-axis values). The response includes the generated file with the chart embedded.

```http
POST /api/pptx/create
```

**Request:**

This example creates a bar chart comparing monthly sales between 2025 and 2024. The labels define the months, and the series array contains two data sets (2025 and 2024 values).

```json
{
  "title": "Sales Analysis",
  "slides": [
    {
      "title": "Monthly Sales",
      "layout": "chart",
      "chart": {
        "type": "bar",
        "data": {
          "labels": ["Jan", "Feb", "Mar", "Apr", "May", "Jun"],
          "series": [
            {
              "name": "2025",
              "values": [45, 52, 58, 65, 70, 78]
            },
            {
              "name": "2024",
              "values": [35, 42, 48, 55, 60, 68]
            }
          ]
        }
      }
    }
  ]
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "pptx-def456",
    "filename": "sales-analysis.pptx",
    "path": "/output/sales-analysis.pptx",
    "size": 98000,
    "slides": 1
  }
}
```

---

#### Repair Presentation

Repairs a PowerPoint file using the PPTX repair engine. The `repairLevel` parameter controls the repair intensity. "auto" runs all 11 fix types. "quick" runs only the most common fixes. "none" skips repair and only validates. The response includes a list of repairs performed and their severity levels.

```http
POST /api/pptx/repair
```

**Request:**

```json
{
  "inputPath": "/input/presentation.pptx",
  "repairLevel": "auto",
  "outputPath": "/output/repaired.pptx"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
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
    "outputPath": "/output/repaired.pptx",
    "size": 128000
  }
}
```

---

#### Validate Presentation

Validates a PowerPoint file against 63 OOXML presets. The response includes the total number of checks, how many passed, how many failed, and any warnings. A document is considered valid when all checks pass with zero failures.

```http
POST /api/pptx/validate
```

**Request:**

```json
{
  "inputPath": "/input/presentation.pptx"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "valid": true,
    "checks": 63,
    "passed": 63,
    "failed": 0,
    "warnings": 2
  }
}
```

---

### Word Document Generation

#### Create Document

Creates a new Word document from a JSON payload. The request defines the title, author, and an array of sections. Each section has a heading, a level (1 for main headings, 2 for subheadings), and body content. The response includes the generated file path, size, and section count.

```http
POST /api/docx/create
```

**Request:**

This example creates a project proposal with 3 sections. The first two are level-1 headings (Executive Summary, Background). The third is a level-2 heading (Objectives) with a numbered list.

```json
{
  "title": "Project Proposal",
  "author": "Project Team",
  "sections": [
    {
      "heading": "Executive Summary",
      "level": 1,
      "content": "This proposal outlines the strategic initiative..."
    },
    {
      "heading": "Background",
      "level": 1,
      "content": "The market analysis indicates..."
    },
    {
      "heading": "Objectives",
      "level": 2,
      "content": "1. Increase market share by 15%\n2. Reduce costs by 10%\n3. Improve customer satisfaction"
    }
  ]
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "docx-ghi789",
    "filename": "project-proposal.docx",
    "path": "/output/project-proposal.docx",
    "size": 85000,
    "sections": 3
  }
}
```

---

### Excel Spreadsheet Generation

#### Create Spreadsheet

Creates a new Excel workbook from a JSON payload. The request defines an array of sheets. Each sheet has a name, headers, data rows, and optional formatting. Formatting options include bold headers, currency formatting for specific columns, and date formatting. The response includes the generated file path, size, and sheet count.

```http
POST /api/xlsx/create
```

**Request:**

This example creates a workbook with two sheets. The "Revenue" sheet has 4 columns with 3 rows of financial data and currency formatting. The "Summary" sheet uses Excel formulas to sum the revenue, expenses, and profit columns.

```json
{
  "title": "Financial Report",
  "sheets": [
    {
      "name": "Revenue",
      "headers": ["Month", "Revenue", "Expenses", "Profit"],
      "rows": [
        ["January", 120000, 80000, 40000],
        ["February", 135000, 85000, 50000],
        ["March", 142000, 88000, 54000]
      ],
      "formatting": {
        "headerStyle": "bold",
        "currencyColumns": [1, 2, 3]
      }
    },
    {
      "name": "Summary",
      "headers": ["Metric", "Value"],
      "rows": [
        ["Total Revenue", "=SUM(Revenue!B2:B4)"],
        ["Total Expenses", "=SUM(Revenue!C2:C4)"],
        ["Net Profit", "=SUM(Revenue!D2:D4)"]
      ]
    }
  ]
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "xlsx-jkl012",
    "filename": "financial-report.xlsx",
    "path": "/output/financial-report.xlsx",
    "size": 45000,
    "sheets": 2
  }
}
```

---

### Design System

#### Get Color Palette

Returns a specific WCAG-compliant color palette by name. The palette includes primary, secondary, accent, background, text, and muted colors, along with contrast ratios for each color pair. All palettes enforce WCAG 2.1 AA compliance with a minimum 4.5:1 contrast ratio.

```http
GET /api/design/palette/:name
```

**Request:**

```bash
curl http://localhost:3000/api/design/palette/corporate-navy
```

**Response:**

```json
{
  "success": true,
  "data": {
    "name": "Corporate Navy",
    "primary": "#1B365D",
    "secondary": "#4A7C9B",
    "accent": "#F4A460",
    "background": "#FFFFFF",
    "text": "#1B365D",
    "muted": "#6B7280",
    "contrast": {
      "primaryBackground": 8.5,
      "textBackground": 12.2
    }
  }
}
```

---

#### List Palettes

Returns all available color palettes with their metadata. Each palette includes its name, URL slug, WCAG compliance level, and colorblind safety status. Use this endpoint to discover which palettes are available for use in document generation.

```http
GET /api/design/palettes
```

**Response:**

```json
{
  "success": true,
  "data": {
    "palettes": [
      {
        "name": "Corporate Navy",
        "slug": "corporate-navy",
        "wcag": "AA",
        "colorblind": "safe"
      },
      {
        "name": "Modern Teal",
        "slug": "modern-teal",
        "wcag": "AA",
        "colorblind": "safe"
      }
    ],
    "total": 10
  }
}
```

---

### Utilities

#### Repair PPTX

Repairs a PowerPoint file with optional validation, repair, and optimization. The `options` object controls which operations to perform. When `validate` is true, the file is checked against 63 OOXML presets. When `repair` is true, known issues are fixed automatically. When `optimize` is true, file size is reduced by removing redundant data.

```http
POST /api/utilities/repair-pptx
```

**Request:**

```json
{
  "inputPath": "/input/presentation.pptx",
  "outputPath": "/output/repaired.pptx",
  "options": {
    "validate": true,
    "repair": true,
    "optimize": true
  }
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "originalSize": 125000,
    "repairedSize": 128000,
    "repairs": 3,
    "validations": 63,
    "passed": 61
  }
}
```

---

#### Clone Options

Tests the deep clone utility by cloning a nested object. The response confirms that the cloned object is a deep copy (equal values but different reference) rather than a shallow copy (same reference). This utility is used internally to prevent mutation of shared configuration objects.

```http
POST /api/utilities/clone-options
```

**Request:**

```json
{
  "options": {
    "title": "Test",
    "nested": {
      "value": 123
    }
  }
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "original": {
      "title": "Test",
      "nested": {
        "value": 123
      }
    },
    "cloned": {
      "title": "Test",
      "nested": {
        "value": 123
      }
    },
    "deepEqual": true,
    "referenceEqual": false
  }
}
```

---

## Error Handling

### Error Response Format

All error responses follow this standard format. The `code` field is a machine-readable error code. The `message` field is a human-readable description. The `details` field contains additional context about the error. The `timestamp` and `requestId` fields help with debugging and log correlation.

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": {
      "field": "slides",
      "reason": "must be a non-empty array"
    }
  },
  "timestamp": "2026-01-15T10:30:00Z",
  "requestId": "req-abc123"
}
```

### Error Codes

This table lists all error codes returned by the API. Each code maps to a specific HTTP status code. Use the code to programmatically handle errors in your client code.

| Code | Status | Description |
|------|--------|-------------|
| `VALIDATION_ERROR` | 400 | Invalid request parameters |
| `UNAUTHORIZED` | 401 | Missing or invalid authentication |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `RATE_LIMITED` | 429 | Rate limit exceeded |
| `NOT_FOUND` | 404 | Resource not found |
| `INTERNAL_ERROR` | 500 | Server error |
| `SERVICE_UNAVAILABLE` | 503 | Service temporarily unavailable |

---

## Request/Response Headers

### Request Headers

These headers are used in API requests. `Content-Type` must be `application/json` for POST requests. `X-API-Key` or `Authorization` is required for authentication. `X-Request-ID` is optional and used for log correlation.

| Header | Required | Description |
|--------|----------|-------------|
| `Content-Type` | Yes | `application/json` |
| `X-API-Key` | Conditional | API key for authentication |
| `Authorization` | Conditional | JWT bearer token |
| `X-Request-ID` | Optional | Unique request identifier |

### Response Headers

These headers are included in every API response. `X-Request-ID` echoes back the request ID for log correlation. The three `X-RateLimit-*` headers show the rate limit status. `X-Response-Time` shows the server processing time in milliseconds.

| Header | Description |
|--------|-------------|
| `X-Request-ID` | Unique request identifier |
| `X-RateLimit-Limit` | Maximum requests per window |
| `X-RateLimit-Remaining` | Remaining requests |
| `X-RateLimit-Reset` | Window reset timestamp |
| `X-Response-Time` | Response time in milliseconds |

---

## Pagination

List endpoints support pagination via `page` and `limit` query parameters. The response includes a `pagination` object with the current page, limit, total items, total pages, and whether next/previous pages exist.

### List Requests

```http
GET /api/documents?page=1&limit=10
```

### Pagination Response

```json
{
  "success": true,
  "data": {
    "items": [],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 100,
      "pages": 10,
      "hasNext": true,
      "hasPrevious": false
    }
  }
}
```

---

## Bulk Operations

### Create Multiple Documents

Creates multiple documents in a single request. Pass an array of document definitions, each with a type (pptx, docx, xlsx) and the appropriate payload. The response shows how many documents were created and how many failed, along with the details of each generated document.

```http
POST /api/documents/bulk
```

**Request:**

```json
{
  "documents": [
    {
      "type": "pptx",
      "title": "Presentation 1",
      "slides": [{"title": "Slide 1"}]
    },
    {
      "type": "docx",
      "title": "Document 1",
      "sections": [{"heading": "Section 1"}]
    }
  ]
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "created": 2,
    "failed": 0,
    "documents": [
      {
        "id": "pptx-abc123",
        "filename": "presentation-1.pptx"
      },
      {
        "id": "docx-def456",
        "filename": "document-1.docx"
      }
    ]
  }
}
```

---

## Webhooks

Webhooks allow external systems to receive notifications when events occur in MS Office JS. Register a webhook URL and specify which events to subscribe to. The server sends a POST request to your URL with the event payload whenever a subscribed event occurs.

### Register Webhook

```http
POST /api/webhooks
```

**Request:**

```json
{
  "url": "https://your-server.com/webhook",
  "events": ["document.created", "document.repaired"],
  "secret": "your-webhook-secret"
}
```

### Webhook Payload

When a subscribed event occurs, the server sends this payload to your webhook URL. The `event` field identifies the event type. The `data` field contains the event-specific payload. The `secret` field is used to verify the webhook signature.

```json
{
  "event": "document.created",
  "timestamp": "2026-01-15T10:30:00Z",
  "data": {
    "id": "pptx-abc123",
    "filename": "presentation.pptx",
    "size": 125000
  }
}
```

---

## API Versioning

The API supports versioning via the `Accept` header. Use `application/vnd.ms-office-js.v2+json` to target version 2.0.0. The response includes an `apiVersion` field and a `deprecated` flag indicating whether the version is still supported.

### Version Header

```http
Accept: application/vnd.ms-office-js.v2+json
```

### Version Response

```json
{
  "apiVersion": "2.0.0",
  "deprecated": false,
  "sunsetDate": null
}
```

---

## OpenAPI Specification

The complete API specification is available as an OpenAPI 3.0.3 JSON file. Fetch it from the server to get the full schema, including all endpoints, parameters, request bodies, response schemas, and error definitions. You can also view the specification in Swagger UI for interactive exploration.

```http
GET /openapi.json
```

View in Swagger UI:

```http
GET /api/docs
```
