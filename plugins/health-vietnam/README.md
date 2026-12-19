# health-vietnam

Evidence-based multilingual medical Q&A, lab result interpretation, WHO Asia-Pacific clinical calculators, nutrition planning, and 8-language Southeast Asia health navigation skills powered by Health Vietnam's zero-auth Remote MCP server (`https://healthvietnam.com/mcp`).

## Features

- **5 Agent Skills (`skills/`)**: `medical-qa-research`, `lab-result-interpreter`, `nutrition-and-diet-planner`, `maternal-and-family-wellness`, and `sea-multilingual-health-navigator`
- **Zero-Auth Remote MCP (`https://healthvietnam.com/mcp`)**: Streamable HTTP JSON-RPC 2.0 endpoint with 5 documented core read-only tools (`search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `calculate_health_metric`) among 11 live server tools
- **41 Browser-Private Clinical Tools & 15 Languages**: Free WHO Asia-Pacific calculators and evidence-based medical guides across 8 live UI editions (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`) plus 7 regional gateways

## Installation

### Via Marketplace

```bash
claude plugin install health-vietnam@claude-plugin-marketplace
```

### Connect the Zero-Auth Remote MCP Server

```bash
claude mcp add --transport http health-vietnam https://healthvietnam.com/mcp
```

## Available Skills

- `medical-qa-research` - Evidence-based medical Q&A, symptom/medication guides, and red-flag safety screening
- `lab-result-interpreter` - Routine blood test educational interpretation (HbA1c, lipid panel, eGFR, FIB-4, HOMA-IR)
- `nutrition-and-diet-planner` - WHO Asia-Pacific BMI, BMR/TDEE, visceral fat risk, and protein/macro targets
- `maternal-and-family-wellness` - Pregnancy due-date tracking, VNHA/ESC blood pressure & MAP, sleep, and hydration
- `sea-multilingual-health-navigator` - Navigate 28 clinical specialties, 131 sub-specialties, and 961 A-Z topics in 8 languages

## Clinical & Privacy Notice

All tools and guides are strictly informational and educational, not a substitute for professional medical diagnosis or treatment. Avoid sending identifiable patient records (PHI/PII) to external endpoints.

## Source & License

- Source repository: [healthvietnam/healthvietnam.com](https://github.com/healthvietnam/healthvietnam.com)
- License: [CC-BY-4.0](./LICENSE)
