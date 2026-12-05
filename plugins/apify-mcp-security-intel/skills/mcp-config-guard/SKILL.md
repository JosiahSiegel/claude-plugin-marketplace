---
name: mcp-config-guard
description: "Audit MCP client configurations (.mcp.json, .cursor/mcp.json, .vscode/mcp.json, claude_desktop_config.json, mcp.yaml) and AI agent rules (AGENTS.md, .cursorrules) for hardcoded secrets, unpinned npx/uvx commands, shell injection, SSRF, and prompt injection using CraftCamp1/mcp-config-guard. PROACTIVELY activate before committing MCP configs or adding third-party servers. Provides: 16 static rules (MCP001-MCP016), safe --fix remediation, SARIF 2.1.0 CI workflows, and pre-commit setup."
---

# MCP Config Guard Security Audit

Audit MCP server manifests and AI agent instruction files with zero runtime dependencies using `CraftCamp1/mcp-config-guard` (MIT, Node.js >= 20).

## Run Locally (Canonical GitHub Invoker)

```bash
npx -y github:CraftCamp1/mcp-config-guard .
```

Generate JSON or SARIF 2.1.0 output for CI and GitHub Code Scanning:

```bash
npx -y github:CraftCamp1/mcp-config-guard . --format sarif > mcp-config-guard.sarif
npx -y github:CraftCamp1/mcp-config-guard . --format json
```

Apply safe auto-remediation (timeouts, safer defaults):

```bash
npx -y github:CraftCamp1/mcp-config-guard . --fix
```

## GitHub Action (`CraftCamp1/mcp-config-guard@v1`)

```yaml
name: MCP Config Security Audit
on: [push, pull_request]
permissions:
  contents: read
  security-events: write
jobs:
  mcp-config-guard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: CraftCamp1/mcp-config-guard@v1
        with:
          path: .
          fail-on: error
          sarif-file: mcp-config-guard.sarif
      - if: always() && hashFiles('mcp-config-guard.sarif') != ''
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: mcp-config-guard.sarif
          category: mcp-config-guard
```

## pre-commit Hook

```yaml
repos:
  - repo: https://github.com/CraftCamp1/mcp-config-guard
    rev: v1.1.1
    hooks:
      - id: mcp-config-guard
```

## Core Rules Audited (`MCP001`-`MCP016`)

1. Hardcoded API keys, bearer tokens, and raw credentials in `env` or `headers`.
2. Unpinned `npx` / `uvx` / `docker` package executions vulnerable to supply-chain drift.
3. Unsafe shell invocation wrappers (`sh -c`, `bash -c`, `cmd /c`) in stdio configs.
4. Plaintext `http://` remote MCP URLs, localhost/cloud metadata SSRF targets, and missing timeouts.
5. Hidden Unicode control characters and prompt-injection patterns in `AGENTS.md` and `.cursorrules`.
