---
title: docs-mcp-server
excerpt: "Model Context Protocol (MCP) server exposing docs2llm semantic chunks and llms.txt indexs to AI coding agents."
categories:
  - projects
tags:
  - Open Source
  - Artificial Intelligence
---

Reference GitHub Repository: ([jtaubenheim.github.com/docs-mcp-server](https://github.com/jtaubenheim/docs-mcp-server))

# docs-mcp-server

**A Model Context Protocol (MCP) server that exposes `docs2llm` semantic chunks and `llms.txt` indexes as live, queryable tools for AI coding agents.**

While static `llms.txt` files give Large Language Models a top-level map of a documentation site, AI coding assistants (such as Cursor, Claude Code, VS Code Copilot, and Claude Desktop) perform best when they can actively query and retrieve targeted sections on demand without saturating their context window. `docs-mcp-server` bridges this gap by wrapping the AST-cleaned `chunks.jsonl` and `llms.txt` artifacts produced by [`docs2llm`](https://github.com/jtaubenheim/docs2llm) in a lightweight `stdio` MCP server.

---

## End-to-End Architecture

{% include figure popup=true image_path="/assets/images/mcp-server-workflow.png" %}

```mermaid
flowchart LR
    A[Raw .md / .mdx Docs] --> B[docs2llm CLI<br/>AST Cleaner & Chunker]
    B --> C[chunks.jsonl & llms.txt]
    C --> D[docs-mcp-server<br/>MCP stdio Transport]
    D --> E{MCP Capabilities}
    E --> F[Tool: search_docs<br/>Weighted Breadcrumb Search]
    E --> G[Tool: list_doc_topics<br/>Structural Topic Map]
    E --> H[Resource: docs://llms.txt<br/>Canonical Index]
    F & G & H --> I[AI Agents<br/>Cursor / Claude Code / VS Code]
```

---

## Exposed Capabilities

| Type | Name / URI | Description |
| :--- | :--- | :--- |
| **Tool** | `search_docs` | Performs weighted keyword scoring across hierarchical breadcrumbs (`Page > H2 > H3`) and chunk text, returning top matching sections with canonical URLs and token counts. |
| **Tool** | `list_doc_topics` | Lists all indexed pages, section breadcrumbs, canonical links, and token budgets so an agent can map out available documentation before querying. |
| **Resource** | `docs://llms.txt` | Exposes the spec-compliant `llms.txt` index directly as a readable Markdown resource. |

---

## Installation & Local Verification

### 1. Clone and Install
```bash
git clone [https://github.com/jtaubenheim/docs-mcp-server.git](https://github.com/jtaubenheim/docs-mcp-server.git)
cd docs-mcp-server
npm install
npm run build
```

### 2. Configure Artifact Paths (Optional)
By default, the server looks for sibling artifacts at `../docs2llm/dist/chunks.jsonl` and `../docs2llm/dist/llms.txt`. You can override these paths using environment variables:

* `DOCS_CHUNKS_PATH`: Absolute path to your generated `chunks.jsonl` file.
* `DOCS_LLMS_TXT_PATH`: Absolute path to your generated `llms.txt` file.

### 3. Test with MCP Inspector
Verify tools and resources interactively in your browser before connecting an IDE:

```bash
npx @modelcontextprotocol/inspector@latest npx tsx src/index.ts
```
<img width="3826" height="1855" alt="image" src="https://github.com/user-attachments/assets/5be02e26-c6c3-455f-a879-118752e25a1a" />

---

## Client Configuration (`mcp.json`)

Add `docs-mcp-server` to your AI coding client using **absolute paths**:

### Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "project-docs": {
      "command": "node",
      "args": ["/absolute/path/to/docs-mcp-server/dist/index.js"],
      "env": {
        "DOCS_CHUNKS_PATH": "/absolute/path/to/docs2llm/dist/chunks.jsonl",
        "DOCS_LLMS_TXT_PATH": "/absolute/path/to/docs2llm/dist/llms.txt"
      }
    }
  }
}
```

### Claude Code (`.mcp.json`)
```json
{
  "mcpServers": {
    "project-docs": {
      "command": "node",
      "args": ["/absolute/path/to/docs-mcp-server/dist/index.js"],
      "env": {
        "DOCS_CHUNKS_PATH": "/absolute/path/to/docs2llm/dist/chunks.jsonl",
        "DOCS_LLMS_TXT_PATH": "/absolute/path/to/docs2llm/dist/llms.txt"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "project-docs": {
      "type": "stdio",
      "command": "node",
      "args": ["/absolute/path/to/docs-mcp-server/dist/index.js"],
      "env": {
        "DOCS_CHUNKS_PATH": "/absolute/path/to/docs2llm/dist/chunks.jsonl",
        "DOCS_LLMS_TXT_PATH": "/absolute/path/to/docs2llm/dist/llms.txt"
      }
    }
  }
}
```

---

## Related Project

* **[docs2llm](https://github.com/jtaubenheim/docs2llm):** The upstream AST-based CLI pipeline that strips MDX/JSX noise and generates the `llms.txt` and `chunks.jsonl` files served by this repository.
