# Document Generators

## PowerPoint, Word, and Excel Generation Classes

MS Office JS provides native OOXML document generation through three specialized generator classes, each implementing the appropriate Office Open XML standard. The generators produce files that open directly in Microsoft Office without any conversion or compatibility issues.

---

## Generator Overview

The diagram below shows the three generators and their input/output flow. All three accept JSON requests, templates, and data as input. PptxGenerator produces `.pptx` files using PptxGenJS. DocxGenerator produces `.docx` files using docxtemplater. XlsxGenerator produces `.xlsx` files using ExcelJS. Each generator handles validation, formatting, and OOXML compliance internally.

```mermaid
graph TB
    subgraph "Input"
        A1[JSON Request]
        A2[Template]
        A3[Data]
    end
    
    subgraph "Generators"
        B1[PptxGenerator<br/>PptxGenJS]
        B2[DocxGenerator<br/>docxtemplater]
        B3[XlsxGenerator<br/>ExcelJS]
    end
    
    subgraph "Output"
        C1[.pptx<br/>PowerPoint]
        C2[.docx<br/>Word]
        C3[.xlsx<br/>Excel]
    end
    
    A1 --> B1
    A1 --> B2
    A1 --> B3
    
    A2 --> B1
    A2 --> B2
    A2 --> B3
    
    A3 --> B1
    A3 --> B2
    A3 --> B3
    
    B1 --> C1
    B2 --> C2
    B3 --> C3
```

---

## PptxGenerator

The PptxGenerator is the most complex generator at 780 lines. It wraps PptxGenJS and provides a high-level API for creating PowerPoint presentations. The class accepts options (title, author, template), manages slides, and produces a Buffer containing the `.pptx` file.

### Class Structure

The UML diagram below shows the PptxGenerator class and its associated slide types. The class has a private `options` object, a private `presenter` (PptxGenJS instance), and public methods for creating slides of different types. Each slide type (TitleSlide, ContentSlide, TableSlide, ChartSlide) has specific properties that map to PowerPoint layouts.

```mermaid
classDiagram
    class PptxGenerator {
        -options: PptxOptions
        -presenter: PptxGenJS
        +create(options: PptxOptions): Promise~Buffer~
        +addSlide(slide: Slide): void
        +addTitleSlide(slide: TitleSlide): void
        +addContentSlide(slide: ContentSlide): void
        +addTableSlide(slide: TableSlide): void
        +addChartSlide(slide: ChartSlide): void
        +save(): Promise~Buffer~
    }
    
    class Slide {
        +title: string
        +layout: string
        +content: string
        +speakerNotes: string
    }
    
    class TitleSlide {
        +title: string
        +subtitle: string
        +author: string
    }
    
    class ContentSlide {
        +title: string
        +content: string
        +bullets: string[]
    }
    
    class TableSlide {
        +title: string
        +table: TableData
    }
    
    class ChartSlide {
        +title: string
        +chart: ChartData
    }
    
    PptxGenerator --> Slide
    PptxGenerator --> TitleSlide
    PptxGenerator --> ContentSlide
    PptxGenerator --> TableSlide
    PptxGenerator --> ChartSlide
```

### Slide Layouts

The diagram below shows the 9 supported slide layouts. Title Slide is used for the cover slide. Title and Content is the most common layout for body slides. Two Content places text side by side. Section Header marks transitions between sections. Comparison places two columns for before/after or option A/B. Title Only gives a blank canvas with just a title. Blank is completely empty. Content with Caption adds a small caption below the content. Picture with Caption is designed for images with captions.

```mermaid
graph TB
    subgraph "Layout Types"
        A1[Title Slide]
        A2[Title and Content]
        A3[Two Content]
        A4[Section Header]
        A5[Comparison]
        A6[Title Only]
        A7[Blank]
        A8[Content with Caption]
        A9[Picture with Caption]
    end
    
    subgraph "Usage"
        B1[Cover Slide]
        B2[Content Slide]
        B3[Data Slide]
        B4[Transition Slide]
    end
    
    A1 --> B1
    A2 --> B2
    A3 --> B2
    A4 --> B4
    A5 --> B3
    A6 --> B2
    A7 --> B2
    A8 --> B2
    A9 --> B2
```

### Request Format

This JSON payload creates a 3-slide presentation. The first slide uses the "title" layout with a subtitle. The second slide uses the "content" layout with bullet points and speaker notes. The third slide uses the "table" layout with a 4-column table showing quarterly metrics. The `formatting` object on the table specifies bold headers and currency formatting for the numeric columns.

```json
{
  "title": "Quarterly Report",
  "author": "Finance Team",
  "template": "corporate-navy",
  "slides": [
    {
      "title": "Q4 2025 Results",
      "layout": "title",
      "subtitle": "Strong performance across all segments"
    },
    {
      "title": "Revenue Overview",
      "layout": "content",
      "content": "Total revenue: $10.2M (+15% YoY)",
      "bullets": [
        "North America: $6.1M (+12%)",
        "Europe: $2.8M (+18%)",
        "Asia Pacific: $1.3M (+25%)"
      ],
      "speakerNotes": "Please refer to the detailed breakdown on the next slide"
    },
    {
      "title": "Key Metrics",
      "layout": "table",
      "table": {
        "headers": ["Metric", "Q3", "Q4", "Change"],
        "rows": [
          ["Revenue", "$8.9M", "$10.2M", "+15%"],
          ["Profit", "$1.8M", "$2.1M", "+17%"],
          ["Customers", "1,200", "1,450", "+21%"]
        ],
        "formatting": {
          "headerStyle": "bold",
          "currencyColumns": [1, 2, 3]
        }
      }
    }
  ]
}
```

### Chart Types

The diagram below shows the 6 supported chart types and their data formats. Bar Chart, Line Chart, Pie Chart, and Doughnut Chart use labels and values. Bar Chart and Line Chart support multiple series for comparison. Scatter Plot uses x/y value pairs. Area Chart is similar to Line Chart but with filled areas.

```mermaid
graph TB
    subgraph "Chart Types"
        A1[Bar Chart]
        A2[Line Chart]
        A3[Pie Chart]
        A4[Doughnut Chart]
        A5[Scatter Plot]
        A6[Area Chart]
    end
    
    subgraph "Data Format"
        B1[Labels]
        B2[Series]
        B3[Values]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    A5 --> B1
    A6 --> B1
    
    A1 --> B2
    A2 --> B2
    A5 --> B2
    
    A1 --> B3
    A2 --> B3
    A3 --> B3
    A4 --> B3
    A5 --> B3
    A6 --> B3
```

### Chart Request

This JSON payload creates a bar chart comparing monthly sales between 2025 and 2024. The `labels` array defines the x-axis categories (months). The `series` array contains two data sets, one for each year. The `options` object controls legend visibility, value display, and legend position.

```json
{
  "title": "Sales Analysis",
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
    },
    "options": {
      "showLegend": true,
      "showValue": true,
      "legendPosition": "bottom"
    }
  }
}
```

---

## DocxGenerator

The DocxGenerator produces Word documents using docxtemplater. It supports sections with headings, paragraphs, tables, and lists. The class accepts options (title, author, template), manages sections, and produces a Buffer containing the `.docx` file.

### Class Structure

The UML diagram below shows the DocxGenerator class and its associated types. The class has a private `options` object, a private `document` (docxtemplater instance), and public methods for adding sections, headings, paragraphs, and tables. Each Section has a heading, level, and content.

```mermaid
classDiagram
    class DocxGenerator {
        -options: DocxOptions
        -document: Document
        +create(options: DocxOptions): Promise~Buffer~
        +addSection(section: Section): void
        +addHeading(heading: Heading): void
        +addParagraph(paragraph: Paragraph): void
        +addTable(table: TableData): void
        +save(): Promise~Buffer~
    }
    
    class Section {
        +heading: string
        +level: number
        +content: string
    }
    
    class Heading {
        +text: string
        +level: number
    }
    
    class Paragraph {
        +text: string
        +style: string
    }
    
    DocxGenerator --> Section
    DocxGenerator --> Heading
    DocxGenerator --> Paragraph
```

### Document Structure

The diagram below shows the hierarchical structure of a generated Word document. The document starts with a Title Page and Table of Contents. The Body contains sections organized by heading level (H1, H2, H3). Each section can contain paragraphs, tables, and lists. The document ends with an Appendix section.

```mermaid
graph TB
    subgraph "Document Structure"
        A1[Title Page]
        A2[Table of Contents]
        A3[Body]
        A4[Appendix]
    end
    
    subgraph "Body Sections"
        B1[Heading 1]
        B2[Heading 2]
        B3[Heading 3]
        B4[Paragraph]
        B5[Table]
        B6[List]
    end
    
    A1 --> A2
    A2 --> A3
    A3 --> A4
    
    A3 --> B1
    B1 --> B2
    B2 --> B3
    B3 --> B4
    B3 --> B5
    B3 --> B6
```

### Request Format

This JSON payload creates a 3-section Word document. The first two sections use level-1 headings (Executive Summary, Background) with paragraph content. The third section uses a level-1 heading (Timeline) with a 3-column table showing project phases, durations, and deliverables.

```json
{
  "title": "Project Proposal",
  "author": "Project Team",
  "template": "academic",
  "sections": [
    {
      "heading": "Executive Summary",
      "level": 1,
      "content": "This proposal outlines the strategic initiative to expand our market presence in the enterprise segment."
    },
    {
      "heading": "Background",
      "level": 1,
      "content": "The market analysis indicates significant growth opportunities in the enterprise sector."
    },
    {
      "heading": "Objectives",
      "level": 1,
      "content": "Our primary objectives are:"
    },
    {
      "heading": "Market Expansion",
      "level": 2,
      "content": "Increase market share by 15% through targeted sales initiatives."
    },
    {
      "heading": "Cost Optimization",
      "level": 2,
      "content": "Reduce operational costs by 10% through process automation."
    },
    {
      "heading": "Timeline",
      "level": 1,
      "table": {
        "headers": ["Phase", "Duration", "Deliverable"],
        "rows": [
          ["Planning", "Q1 2026", "Strategy Document"],
          ["Execution", "Q2-Q3 2026", "Implementation"],
          ["Review", "Q4 2026", "Performance Report"]
        ]
      }
    }
  ]
}
```

---

## XlsxGenerator

The XlsxGenerator produces Excel workbooks using ExcelJS. It supports multiple sheets, headers, data rows, formulas, and formatting. The class accepts options (title), manages sheets, and produces a Buffer containing the `.xlsx` file.

### Class Structure

The UML diagram below shows the XlsxGenerator class and its associated types. The class has a private `options` object, a private `workbook` (ExcelJS Workbook instance), and public methods for adding sheets, rows, charts, and formatting. Each Sheet has a name, headers, rows, and formatting options.

```mermaid
classDiagram
    class XlsxGenerator {
        -options: XlsxOptions
        -workbook: Workbook
        +create(options: XlsxOptions): Promise~Buffer~
        +addSheet(sheet: Sheet): void
        +addRow(sheet: string, row: Row): void
        +addChart(sheet: string, chart: ChartData): void
        +format(sheet: string, formatting: Formatting): void
        +save(): Promise~Buffer~
    }
    
    class Sheet {
        +name: string
        +headers: string[]
        +rows: Row[]
        +formatting: Formatting
    }
    
    class Row {
        +values: CellValue[]
    }
    
    class CellValue {
        +value: string|number|boolean
        +formula: string
        +format: string
    }
    
    XlsxGenerator --> Sheet
    Sheet --> Row
    Row --> CellValue
```

### Spreadsheet Structure

The diagram below shows the hierarchical structure of a generated Excel workbook. The workbook contains multiple sheets (Sheet 1, Sheet 2, Sheet 3). Each sheet has headers, data rows, a summary row, and optionally a chart. The summary row typically contains SUM, AVERAGE, or other aggregation formulas.

```mermaid
graph TB
    subgraph "Workbook"
        A1[Sheet 1]
        A2[Sheet 2]
        A3[Sheet 3]
    end
    
    subgraph "Sheet Structure"
        B1[Headers]
        B2[Data Rows]
        B3[Summary Row]
        B4[Chart]
    end
    
    A1 --> B1
    A1 --> B2
    A1 --> B3
    A1 --> B4
    
    A2 --> B1
    A2 --> B2
    A2 --> B3
```

### Request Format

This JSON payload creates a workbook with two sheets. The "Revenue" sheet has 4 columns (Month, Revenue, Expenses, Profit) with 3 rows of data and currency formatting on the numeric columns. The "Summary" sheet uses Excel formulas to sum the Revenue, Expenses, and Profit columns from the Revenue sheet.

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
        "currencyColumns": [1, 2, 3],
        "dateColumns": [0]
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

---

## Common Features

### Formatting Options

The diagram below shows the three categories of formatting supported by the generators. Text Formatting controls bold, italic, underline, font size, font color, and font family. Cell Formatting (Excel only) controls background color, border style, alignment, number format, and text wrap. Layout Formatting controls column width, row height, margins, and orientation.

```mermaid
graph TB
    subgraph "Text Formatting"
        A1[Bold]
        A2[Italic]
        A3[Underline]
        A4[Font Size]
        A5[Font Color]
        A6[Font Family]
    end
    
    subgraph "Cell Formatting"
        B1[Background Color]
        B2[Border Style]
        B3[Alignment]
        B4[Number Format]
        B5[Text Wrap]
    end
    
    subgraph "Layout Formatting"
        C1[Column Width]
        C2[Row Height]
        C3[Margins]
        C4[Orientation]
    end
    
    A1 --> D1[Formatted Document]
    A2 --> D1
    A3 --> D1
    A4 --> D1
    A5 --> D1
    A6 --> D1
    
    B1 --> D1
    B2 --> D1
    B3 --> D1
    B4 --> D1
    B5 --> D1
    
    C1 --> D1
    C2 --> D1
    C3 --> D1
    C4 --> D1
```

### Color Palettes Integration

The generators integrate with the 10 WCAG-compliant color palettes. Each palette defines primary, secondary, accent, background, text, and muted colors. These colors are applied to slide backgrounds, text, chart series, and table headers. The color engine ensures WCAG 2.1 AA compliance with a minimum 4.5:1 contrast ratio.

```mermaid
graph TB
    subgraph "Available Palettes"
        A1[Corporate Navy]
        A2[Modern Teal]
        A3[Dark Executive]
        A4[Forest Green]
        A5[Warm Neutral]
    end
    
    subgraph "Application"
        B1[Slide Background]
        B2[Text Color]
        B3[Chart Colors]
        B4[Table Headers]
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
    
    A1 --> B4
    A2 --> B4
    A3 --> B4
    A4 --> B4
    A5 --> B4
```

---

## Quality Assurance

### OOXML Validation

The OOXML Validator checks 63 presets across 5 categories. Shape Presets verify that shape types match their intended use. Chart Labels ensure all data series have visible labels. Table Structure validates row/column counts and header rows. Image Formats check that embedded images use supported formats. Font Embedding verifies that custom fonts are properly embedded.

```mermaid
graph TB
    subgraph "Validation Checks"
        A1[Shape Presets]
        A2[Chart Labels]
        A3[Table Structure]
        A4[Image Formats]
        A5[Font Embedding]
    end
    
    subgraph "Validation Results"
        B1[Pass]
        B2[Warning]
        B3[Error]
    end
    
    A1 --> B1
    A1 --> B2
    A1 --> B3
    
    A2 --> B1
    A2 --> B2
    
    A3 --> B1
    A3 --> B2
    A3 --> B3
    
    A4 --> B1
    A4 --> B2
    
    A5 --> B1
    A5 --> B2
```

### PPTX Repair

The PPTX Repair engine fixes 11 known bugs. Shape Preset Fix corrects mismatched shape types. Chart Label Fix adds missing data labels. Table Structure Fix repairs malformed tables. Image Format Fix converts unsupported image formats. Font Fallback substitutes missing fonts. The repair engine supports two levels: Auto-Repair runs all fixes, Quick Repair runs only the most common fixes.

```mermaid
graph TB
    subgraph "Repair Types"
        A1[Shape Preset Fix]
        A2[Chart Label Fix]
        A3[Table Structure Fix]
        A4[Image Format Fix]
        A5[Font Fallback]
    end
    
    subgraph "Repair Levels"
        B1[Auto-Repair]
        B2[Quick Repair]
        B3[No Repair]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    A5 --> B1
    
    A1 --> B2
    A2 --> B2
```

---

## Performance

### Benchmarks

The table below shows the performance benchmarks for each generator. PptxGenerator is the slowest at 50 documents per second due to the complexity of PPTX format. DocxGenerator is faster at 75 documents per second. XlsxGenerator is the fastest at 100 documents per second. Memory usage scales with the number of concurrent requests.

| Generator | Documents/sec | Memory Usage |
|-----------|---------------|--------------|
| **PptxGenerator** | 50 | 128 MB |
| **DocxGenerator** | 75 | 96 MB |
| **XlsxGenerator** | 100 | 64 MB |

### Optimization Tips

Follow these tips to maximize generator performance. Batch Processing generates multiple documents in parallel using Promise.all. Template Reuse caches templates for repeated use instead of re-parsing them. Memory Management streams large documents instead of loading them entirely into memory. Compression enables ZIP compression for output files to reduce size.

---

## Error Handling

### Common Errors

The table below lists the most common generator errors. INVALID_TEMPLATE occurs when the template name does not match any available template. INVALID_CHART_DATA occurs when the chart data structure is malformed. INVALID_TABLE_DATA occurs when the table data structure is malformed. GENERATION_FAILED indicates an internal error during generation. VALIDATION_FAILED occurs when OOXML validation fails after generation.

| Error | Cause | Solution |
|-------|-------|----------|
| `INVALID_TEMPLATE` | Template not found | Check template name |
| `INVALID_CHART_DATA` | Chart data malformed | Validate data structure |
| `INVALID_TABLE_DATA` | Table data malformed | Validate data structure |
| `GENERATION_FAILED` | Internal error | Check logs |
| `VALIDATION_FAILED` | OOXML validation failed | Use repair endpoint |

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "GENERATION_FAILED",
    "message": "Failed to generate document",
    "details": {
      "generator": "PptxGenerator",
      "reason": "Invalid chart data"
    }
  }
}
```

---

## Future Enhancements

The generators will be enhanced in three phases. Phase 2 adds the LLM Content Layer (provider-agnostic interface for content generation), the Design DNA System (12 archetypes with token resolution), and AI Image Generation (embedded images in documents). Phase 3 adds the Web Editor UI (React frontend with live preview), Brand Kits (multi-tenant org-level DNA), and Import/Redesign (PPTX ingest via python-pptx). Phase 4 adds Docker/Kubernetes deployment, SaaS multi-tenancy with OIDC and SOC2, and MCP Registry listing.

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
