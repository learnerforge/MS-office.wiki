# MS Office JS Wiki Sidebar

## Navigation

- **[Home](Home)**
- **[Getting Started](Getting-Started)**
- **[Architecture](Architecture)**
- **[REST API](REST-API)**
- **[MCP Server](MCP-Server)**
- **[Document Generators](Document-Generators)**
- **[Copilot Plugin](Copilot-Plugin)**
- **[Color Palettes](Color-Palettes)**
- **[Security](Security)**
- **[Testing](Testing)**
- **[FAQ](FAQ)**
- **[Contributing](Contributing)**
- **[Changelog](Changelog)**

## Quick Links

- **GitHub**: [Repository](https://github.com/your-org/ms-office-js)
- **npm**: [Package](https://www.npmjs.com/package/ms-office-js)
- **Discord**: [Support](https://discord.gg/ms-office-js)
- **Twitter**: [@msofficejs](https://twitter.com/msofficejs)

## Documentation Sections

### Core

- **Home**: Project overview and status
- **Getting Started**: Installation and quick start
- **Architecture**: System design and pipeline
- **REST API**: HTTP endpoints and examples

### Features

- **MCP Server**: AI integration tools
- **Document Generators**: PPTX, DOCX, XLSX classes
- **Copilot Plugin**: Office integration
- **Color Palettes**: WCAG compliant colors

### Development

- **Security**: Auth and protection
- **Testing**: Test suite and coverage
- **FAQ**: Common questions
- **Contributing**: Development guide

## Version

- **Current**: v2.0.0
- **Status**: Stable
- **License**: Apache 2.0

## Support

- **Issues**: [GitHub Issues](https://github.com/your-org/ms-office-js/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-org/ms-office-js/discussions)
- **Email**: support@ms-office-js.dev

## Stats

- **Source Files**: 19
- **Lines of Code**: 7,451
- **Test Cases**: 28
- **MCP Tools**: 4
- **Color Palettes**: 10
- **PPTX Bug Fixes**: 11
- **OOXML Presets**: 63

## Roadmap

- **Phase 1**: Stabilization ✓
- **Phase 2**: Intelligence (Q1 2026)
- **Phase 3**: Product (Q2 2026)
- **Phase 4**: Scale (Q3 2026)

## Resources

- **OpenAPI Spec**: [View](https://github.com/your-org/ms-office-js/blob/main/openapi.json)
- **MCP Documentation**: [View](https://modelcontextprotocol.io)
- **License**: [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)

## External

- **Node.js**: [Documentation](https://nodejs.org/docs)
- **MCP Protocol**: [Specification](https://spec.modelcontextprotocol.io)
- **Office Open XML**: [Standard](https://www.ecma-international.org/publications/standards/Ecma-376.htm)

## Status

- **Build**: Passing
- **Tests**: 28/28
- **Coverage**: 85%
- **Security**: Passing

## Contact

- **GitHub**: [your-org/ms-office-js](https://github.com/your-org/ms-office-js)
- **npm**: [ms-office-js](https://www.npmjs.com/package/ms-office-js)
- **Discord**: [Join Server](https://discord.gg/ms-office-js)

## License

```
Apache License 2.0
Copyright 2024-2026 MS Office JS Contributors
```

## Updates

- **v2.0.0**: MCP Server, Security, Telemetry
- **v1.5.0**: PPTX Repair, Color Palettes
- **v1.0.0**: Core Generators

## Tags

- **Office**
- **PowerPoint**
- **Word**
- **Excel**
- **MCP**
- **AI**
- **Security**
- **WCAG**

## Search

- [Home](Home)
- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [REST API](REST-API)
- [MCP Server](MCP-Server)
- [Document Generators](Document-Generators)
- [Copilot Plugin](Copilot-Plugin)
- [Color Palettes](Color-Palettes)
- [Security](Security)
- [Testing](Testing)
- [FAQ](FAQ)
- [Contributing](Contributing)
- [Changelog](Changelog)

## Index

- **A**: [Architecture](Architecture), [API](REST-API)
- **B**: [Building](Getting-Started#building)
- **C**: [Color Palettes](Color-Palettes), [Copilot](Copilot-Plugin), [Contributing](Contributing)
- **D**: [Document Generators](Document-Generators), [Design](Architecture#design-system)
- **F**: [FAQ](FAQ)
- **G**: [Getting Started](Getting-Started)
- **H**: [Home](Home)
- **M**: [MCP Server](MCP-Server), [Migration](Changelog#migration)
- **R**: [REST API](REST-API), [Roadmap](Home#roadmap)
- **S**: [Security](Security), [Styles](Color-Palettes#styles)
- **T**: [Testing](Testing), [Troubleshooting](FAQ#troubleshooting)

## Categories

### Getting Started
- [Home](Home)
- [Getting Started](Getting-Started)
- [Architecture](Architecture)

### Core Features
- [REST API](REST-API)
- [MCP Server](MCP-Server)
- [Document Generators](Document-Generators)

### Advanced Features
- [Copilot Plugin](Copilot-Plugin)
- [Color Palettes](Color-Palettes)
- [PPTX Repair](Document-Generators#repair)

### Development
- [Security](Security)
- [Testing](Testing)
- [Contributing](Contributing)

### Reference
- [FAQ](FAQ)
- [Changelog](Changelog)
- [OpenAPI Spec](https://github.com/your-org/ms-office-js/blob/main/openapi.json)

## Quick Start

1. Install: `npm install ms-office-js`
2. Start: `node src/index.js`
3. Test: `node src/test.js`
4. API: http://localhost:3000/api/health
5. MCP: http://localhost:3001/mcp

## Commands

- `npm start`: Start server
- `npm test`: Run tests
- `npm run dev`: Development mode
- `npm run lint`: Lint code
- `npm run build`: Build project

## Environment

- `PORT`: Server port (3000)
- `MCP_PORT`: MCP port (3001)
- `AUTH_MODE`: Auth mode (api-key)
- `API_KEY`: API key
- `ALLOWED_ORIGINS`: CORS origins
- `RATE_LIMIT_MAX`: Rate limit
- `RATE_LIMIT_WINDOW`: Rate window (ms)
- `SECURITY_LOG_ENABLED`: Security logs
- `SECURITY_LOG_DIR`: Log directory

## Ports

- **3000**: REST API
- **3001**: MCP Server
- **8000**: Python Service (optional)

## Files

- `src/index.js`: Main entry
- `src/api/server.js`: REST server
- `src/mcp/server.js`: MCP server
- `src/agents/document-pipeline.js`: Pipeline
- `src/modules/pptx-generator.js`: PPTX
- `src/modules/docx-generator.js`: DOCX
- `src/modules/xlsx-generator.js`: XLSX
- `src/security/auth.js`: Authentication
- `src/security/rate-limiter.js`: Rate limiting
- `src/telemetry/telemetry.js`: Telemetry
- `src/utils/color-palettes.js`: Colors
- `src/utils/pptx-repair.js`: Repair
- `src/ooxml-validator.js`: Validation
- `src/test.js`: Basic tests
- `src/test-comprehensive.js`: Full tests
- `src/openapi.json`: API spec

## Dependencies

- **express**: HTTP server
- **helmet**: Security headers
- **cors**: CORS support
- **pptxgenjs**: PPTX generation
- **docxtemplater**: DOCX generation
- **exceljs**: XLSX generation
- **prom-client**: Prometheus metrics
- **winston**: Logging
- **uuid**: Unique IDs
- **zod**: Validation
- **jsonwebtoken**: JWT
- **jwks-rsa**: JWKS
- **express-rate-limit**: Rate limiting
- **semver**: Versioning

## Dev Dependencies

- **jest**: Testing
- **eslint**: Linting
- **prettier**: Formatting
- **nodemon**: Development

## Scripts

- `start`: `node src/index.js`
- `test`: `jest --coverage`
- `dev`: `nodemon src/index.js`
- `lint`: `eslint src/`
- `build`: `npm run lint && npm test`

## Health Check

- `GET /api/health`: Server status
- `GET /metrics`: Prometheus metrics
- `GET /openapi.json`: API spec

## Examples

### Create PPTX
```bash
curl -X POST http://localhost:3000/api/pptx/create \
  -H "Content-Type: application/json" \
  -d '{"title":"Test","slides":[{"title":"Hello"}]}'
```

### Create DOCX
```bash
curl -X POST http://localhost:3000/api/docx/create \
  -H "Content-Type: application/json" \
  -d '{"title":"Report","sections":[{"heading":"Introduction"}]}'
```

### Create XLSX
```bash
curl -X POST http://localhost:3000/api/xlsx/create \
  -H "Content-Type: application/json" \
  -d '{"sheets":[{"name":"Data","rows":[["A","B"],["1","2"]]}]}'
```

### MCP Tool Call
```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "generate_document",
    "arguments": {
      "type": "pptx",
      "title": "Test Presentation",
      "slides": [{"title": "Hello World"}]
    }
  },
  "id": 1
}
```

## Support

- **Issues**: [GitHub Issues](https://github.com/your-org/ms-office-js/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-org/ms-office-js/discussions)
- **Email**: support@ms-office-js.dev
- **Discord**: [Join Server](https://discord.gg/ms-office-js)

## License

```
Apache License 2.0
Copyright 2024-2026 MS Office JS Contributors
```

## Status

- **Build**: Passing
- **Tests**: 28/28
- **Coverage**: 85%
- **Security**: Passing
- **Dependencies**: 16

## Version

- **Current**: v2.0.0
- **Status**: Stable
- **License**: Apache 2.0
- **Node**: >=18.0
- **TypeScript**: 5.5

## Tags

- **Office**
- **PowerPoint**
- **Word**
- **Excel**
- **MCP**
- **AI**
- **Security**
- **WCAG**
- **OOXML**
- **Design System**
