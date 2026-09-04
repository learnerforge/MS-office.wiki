# Getting Started

## Installation and Quick Start Guide

This guide walks you through installing MS Office JS, configuring your environment, and creating your first document. The entire process takes about 5 minutes on a machine with Node.js 18+ already installed.

---

## Prerequisites

Before installing MS Office JS, verify you have the required software. The diagram below separates required components (Node.js, npm, Git) from optional ones (Python for extended features, Docker for containerized deployment, PowerPoint for local preview). You can run the core document generation features with only the required components.

```mermaid
graph TB
    subgraph "Required"
        A1[Node.js >= 18.0]
        A2[npm >= 9.0]
        A3[Git]
    end
    
    subgraph "Optional"
        B1[Python 3.10+]
        B2[Docker]
        B3[PowerPoint]
    end
    
    A1 --> C1[System Ready]
    A2 --> C1
    A3 --> C1
    
    B1 --> D1[Extended Features]
    B2 --> D1
    B3 --> D1
```

### System Requirements

Check your system against these minimum and recommended specs. The project runs on Windows, macOS, and Linux. For development, 2 GB of RAM is recommended since the test suite uses Jest with parallel workers.

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Node.js** | 18.0 | 20.x LTS |
| **npm** | 9.0 | 10.x |
| **RAM** | 512 MB | 2 GB |
| **Disk** | 100 MB | 500 MB |
| **OS** | Windows/macOS/Linux | Any |

---

## Installation

### Option 1: Clone from GitHub

This is the recommended approach for development. Clone the repository, navigate into the project directory, and run `npm install` to fetch all 16 dependencies.

```bash
# Clone the repository
git clone https://github.com/your-org/ms-office-js.git

# Navigate to project
cd ms-office-js

# Install dependencies
npm install
```

### Option 2: Install from npm

Use this approach if you want to consume MS Office JS as a library in your own project. The global install puts the `ms-office-js` command on your PATH. The local install adds it as a dependency in your `package.json`.

```bash
# Install globally
npm install -g ms-office-js

# Or install locally
npm install ms-office-js
```

### Option 3: Docker Installation

Use Docker for a fully isolated environment. The container image includes Node.js, the MS Office JS server, and all dependencies. The `-p` flags map ports 3000 (REST API) and 3001 (MCP server) from the container to your host machine.

```bash
# Pull the image
docker pull msofficejs/ms-office-js:latest

# Run the container
docker run -p 3000:3000 -p 3001:3001 msofficejs/ms-office-js:latest
```

---

## Configuration

### Environment Variables

Create a `.env` file in the project root with these variables. The `PORT` and `MCP_PORT` variables control which ports the REST API and MCP server listen on. The `AUTH_MODE` and `API_KEY` variables configure authentication. The `RATE_LIMIT_MAX` and `RATE_LIMIT_WINDOW_MS` variables control rate limiting. The `PYTHON_SERVICE_URL` is optional and only needed if you are running the Python service for extended features.

```bash
# Server Configuration
PORT=3000
MCP_PORT=3001

# Security
AUTH_MODE=api-key
API_KEY=your-secure-api-key-here
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001

# Rate Limiting
RATE_LIMIT_MAX=100
RATE_LIMIT_WINDOW_MS=60000

# Logging
LOG_LEVEL=info
LOG_DIR=./logs

# Telemetry
TELEMETRY_ENABLED=true
TELEMETRY_PORT=9090

# Python Service (Optional)
PYTHON_SERVICE_URL=http://localhost:8000
```

### Configuration File

For more complex setups, use a JSON configuration file instead of environment variables. Create `config/default.json` with the server, MCP, security, rate limiting, and logging settings. The server section controls the REST API host and port. The MCP section controls the MCP server. The security section configures authentication mode and allowed origins.

```json
{
  "server": {
    "port": 3000,
    "host": "0.0.0.0"
  },
  "mcp": {
    "port": 3001,
    "host": "0.0.0.0"
  },
  "security": {
    "authMode": "api-key",
    "apiKey": "your-secure-api-key-here",
    "allowedOrigins": ["http://localhost:3000"]
  },
  "rateLimit": {
    "max": 100,
    "windowMs": 60000
  },
  "logging": {
    "level": "info",
    "dir": "./logs"
  }
}
```

---

## Quick Start

### Step 1: Start the Server

Run the development server with hot reload using `npm run dev`, or start the production server with `npm start`. The server will print startup messages indicating the REST API is running on port 3000 and the MCP server on port 3001.

```bash
# Start in development mode
npm run dev

# Or start in production mode
npm start
```

You should see the following output confirming both servers started successfully:

```
[INFO] MS Office JS Server running on port 3000
[INFO] MCP Server running on port 3001
[INFO] Health check: http://localhost:3000/api/health
```

### Step 2: Verify Installation

Run a health check against the REST API. The response includes the server status, version, uptime in seconds, and the status of each service (API, MCP, Python). All services should show "running" or "optional".

```bash
# Health check
curl http://localhost:3000/api/health

# Expected response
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

### Step 3: Run Tests

Run the full test suite to verify all 28 test cases pass. The `test:coverage` script also generates a code coverage report. You should see all 4 test suites pass with 85% coverage.

```bash
# Run all tests
npm test

# Run with coverage
npm run test:coverage

# Expected output
Test Suites: 4 passed, 4 total
Tests:       28 passed, 28 total
Coverage:    85%
```

---

## Creating Your First Document

### PowerPoint Presentation

This curl command creates a 2-slide PowerPoint presentation. The first slide uses the "title" layout with a title and subtitle. The second slide uses the "content" layout with a title and body text. Replace `your-api-key` with the actual API key from your `.env` file.

```bash
curl -X POST http://localhost:3000/api/pptx/create \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d '{
    "title": "My First Presentation",
    "author": "MS Office JS",
    "slides": [
      {
        "title": "Welcome",
        "content": "Hello from MS Office JS!",
        "layout": "title"
      },
      {
        "title": "Features",
        "content": "Native OOXML output with AI integration",
        "layout": "content"
      }
    ]
  }'
```

### Word Document

This curl command creates a Word document with two sections. Each section has a heading and body content. The document is saved to the output directory with the title-based filename.

```bash
curl -X POST http://localhost:3000/api/docx/create \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d '{
    "title": "My First Document",
    "author": "MS Office JS",
    "sections": [
      {
        "heading": "Introduction",
        "content": "This document was generated by MS Office JS."
      },
      {
        "heading": "Features",
        "content": "Native OOXML output with full formatting support."
      }
    ]
  }'
```

### Excel Spreadsheet

This curl command creates a spreadsheet with one sheet named "Data". The sheet has 3 columns (Name, Value, Date) and 3 data rows. The headers are automatically bolded and the date column is formatted as a date.

```bash
curl -X POST http://localhost:3000/api/xlsx/create \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d '{
    "title": "My First Spreadsheet",
    "sheets": [
      {
        "name": "Data",
        "headers": ["Name", "Value", "Date"],
        "rows": [
          ["Item 1", 100, "2026-01-15"],
          ["Item 2", 200, "2026-01-16"],
          ["Item 3", 300, "2026-01-17"]
        ]
      }
    ]
  }'
```

---

## MCP Server Integration

### Using with Claude Desktop

To connect MS Office JS to Claude Desktop, add the following configuration to your `claude_desktop_config.json` file. The `url` points to the MCP server endpoint. The `transport` must be set to `streamable-http` for the HTTP-based transport.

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

### MCP Tool Calls

Once connected, you can call MCP tools via JSON-RPC. This example calls the `generate_document` tool with type "pptx", a title, and one slide. The response includes the generated document as a base64-encoded blob.

```bash
# Generate document via MCP
curl -X POST http://localhost:3001/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
      "name": "generate_document",
      "arguments": {
        "type": "pptx",
        "title": "MCP Generated",
        "slides": [{"title": "Hello"}]
      }
    },
    "id": 1
  }'
```

---

## Development Setup

### Project Structure

The directory layout below shows every file in the project. The `src/` directory contains the main source code organized by concern: `api/` for the REST server, `mcp/` for the MCP server, `agents/` for the document pipeline, `modules/` for the three generators, `security/` for auth and rate limiting, `telemetry/` for metrics and audit, and `utils/` for shared utilities. The `python-service/` directory contains the optional FastAPI service. The `test/` directory contains 4 test files.

```
ms-office-js/
├── src/
│   ├── index.js                 # Main entry point
│   ├── api/
│   │   └── server.js            # REST API server
│   ├── mcp/
│   │   └── server.js            # MCP server
│   ├── agents/
│   │   └── document-pipeline.js # Document pipeline
│   ├── modules/
│   │   ├── pptx-generator.js    # PowerPoint generator
│   │   ├── docx-generator.js    # Word generator
│   │   └── xlsx-generator.js    # Excel generator
│   ├── security/
│   │   ├── auth.js              # Authentication
│   │   └── rate-limiter.js      # Rate limiting
│   ├── telemetry/
│   │   ├── telemetry.js         # Prometheus metrics
│   │   └── audit.js             # Audit logging
│   ├── utils/
│   │   ├── color-palettes.js    # WCAG color palettes
│   │   ├── pptx-repair.js       # PPTX repair utilities
│   │   └── clone-options.js     # Deep clone utility
│   └── ooxml-validator.js       # OOXML validation
├── python-service/
│   ├── main.py                  # FastAPI service
│   └── routers/
│       ├── design.py            # Design system API
│       ├── viz.py               # Visualization API
│       ├── layout.py            # Layout optimization
│       └── visualqa.py          # Visual QA checks
├── test/
│   ├── test.js                  # Basic tests
│   ├── test-comprehensive.js    # Full test suite
│   ├── test-pptx-repair.js      # Repair tests
│   └── test-color-palettes.js   # Color palette tests
├── openapi.json                 # OpenAPI 3.0.3 specification
├── package.json
└── README.md
```

### Running in Development

Use these npm scripts during development. The `dev` script runs the server with nodemon for hot reload. The `lint` script runs ESLint to check code style. The `format` script runs Prettier to auto-format. The `test:watch` script runs Jest in watch mode so tests re-run on every file save.

```bash
# Start with hot reload
npm run dev

# Run linter
npm run lint

# Run formatter
npm run format

# Run tests in watch mode
npm run test:watch
```

---

## API Reference

### Base URLs

The system exposes three network endpoints. The REST API on port 3000 handles HTTP requests for document generation. The MCP server on port 3001 handles JSON-RPC requests from AI assistants. The optional Python service on port 8000 provides extended features like the design system and visual QA. The metrics endpoint on port 9090 serves Prometheus metrics.

| Service | URL | Port |
|---------|-----|------|
| **REST API** | http://localhost:3000 | 3000 |
| **MCP Server** | http://localhost:3001 | 3001 |
| **Python Service** | http://localhost:8000 | 8000 |
| **Metrics** | http://localhost:9090 | 9090 |

### Authentication

The system supports two authentication methods. API key authentication uses the `X-API-Key` header. JWT authentication uses the `Authorization: Bearer` header. Both methods are configured via the `AUTH_MODE` environment variable.

```bash
# API Key authentication
curl -H "X-API-Key: your-api-key" http://localhost:3000/api/health

# Bearer token authentication
curl -H "Authorization: Bearer your-jwt-token" http://localhost:3000/api/health
```

### Rate Limiting

The rate limiter uses a sliding window algorithm with four tiers. The free tier allows 100 requests per minute with a burst of 20. The basic tier allows 1,000 requests per minute. The pro tier allows 10,000 requests per minute. The enterprise tier has no limits.

| Tier | Requests | Window | Burst |
|------|----------|--------|-------|
| **Free** | 100 | 1 minute | 20 |
| **Basic** | 1,000 | 1 minute | 100 |
| **Pro** | 10,000 | 1 minute | 500 |
| **Enterprise** | Unlimited | - | - |

---

## Troubleshooting

### Common Issues

#### Port Already in Use

If port 3000 is already occupied by another process, find and kill it using the Windows `netstat` and `taskkill` commands below. On macOS or Linux, use `lsof -i :3000` and `kill -9 <PID>` instead.

```bash
# Find process using port 3000
netstat -ano | findstr :3000

# Kill the process
taskkill /PID <PID> /F
```

#### Permission Denied

If you get permission errors when installing globally, configure npm to use a user-level prefix directory. This avoids the need for `sudo` on macOS/Linux.

```bash
# Fix npm permissions
npm config set prefix ~/.npm-global
export PATH=~/.npm-global/bin:$PATH
```

#### Missing Dependencies

If the `npm install` fails or produces errors, clear the npm cache, delete the `node_modules` directory, and reinstall. This resolves most dependency conflicts.

```bash
# Clear npm cache
npm cache clean --force

# Reinstall dependencies
rm -rf node_modules
npm install
```

### Debug Mode

Enable verbose debug logging by setting the `DEBUG` environment variable to `ms-office-js:*`. This prints detailed information about every request, pipeline step, and generator operation to the console.

```bash
# Enable debug logging
DEBUG=ms-office-js:* npm start

# Or set environment variable
set DEBUG=ms-office-js:*
npm start
```

### Health Check

Run these three commands to verify all services are running. The first checks the REST API. The second checks the MCP server. The third checks the Prometheus metrics endpoint.

```bash
# Check server status
curl http://localhost:3000/api/health

# Check MCP status
curl http://localhost:3001/mcp

# Check metrics
curl http://localhost:9090/metrics
```

---

## Next Steps

Now that you have the project running, explore these sections to learn more:

1. **[Architecture](Architecture)**: Understand the 5-agent pipeline, state model, and design system
2. **[REST API](REST-API)**: Explore all 9 HTTP endpoints with request/response examples
3. **[MCP Server](MCP-Server)**: Integrate with Claude Desktop, Copilot, and other AI assistants
4. **[Document Generators](Document-Generators)**: Create custom PPTX, DOCX, and XLSX documents
5. **[Color Palettes](Color-Palettes)**: Apply 10 WCAG-compliant color palettes to your documents
6. **[Security](Security)**: Configure OAuth 2.1, API keys, and rate limiting
7. **[Testing](Testing)**: Run and write tests with 85% code coverage
8. **[FAQ](FAQ)**: Find answers to common questions and troubleshooting tips

---

## Support

If you run into issues not covered here, reach out through these channels:

- **GitHub Issues**: [Report bugs](https://github.com/your-org/ms-office-js/issues)
- **GitHub Discussions**: [Ask questions](https://github.com/your-org/ms-office-js/discussions)
- **Discord**: [Join community](https://discord.gg/ms-office-js)
- **Email**: support@ms-office-js.dev
