# Git Repository Inspector MCP (`git-repository`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-mcp-7c3aed.svg)](https://marketplace.ostrojs.com/mcp/git-repository)
[![Category](https://img.shields.io/badge/Category-git-f59e0b.svg)](https://marketplace.ostrojs.com/mcp/git-repository)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/mcp/git-repository)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fmcp-1f2937.svg)](https://github.com/OstroCowork/git-repository)

Rich Git history, blame, branch diff, and commit search over Model Context Protocol.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`mcp.json`](./mcp.json) | Canonical MCP server manifest, `stdio` launch configuration, and repository metadata |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Server Configuration

- **Extension Type:** `mcp` (`git`)
- **Publisher Tier:** `official_default` · **Audience:** `agent_callable` · **Removable:** `true`
- **Transport:** `stdio`

| Field | Value |
| :--- | :--- |
| **Command** | `npx` |
| **Arguments** | `["-y", "@cyanheads/git-mcp-server"]` |
| **Required Environment** | None (`requiredEnv: []`) |

---

## Capabilities & Usage

- **Deep Git Inspection:** Exposes commit history traversal, branch comparison diffs, line-by-line blame attribution, and commit message/patch search over MCP.
- **Chat Invocation:** Attach explicitly in chat via `@mcp:git-repository` or rely on automatic on-demand MCP discovery.

### Example Prompts
- `@mcp:git-repository Compare the current branch diff against main and list modified services.`
- `@mcp:git-repository Inspect git blame and recent commits touching the plugin validator.`

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/mcp/git-repository](https://marketplace.ostrojs.com/mcp/git-repository)
- **Repository:** [https://github.com/OstroCowork/git-repository](https://github.com/OstroCowork/git-repository)
- **Issues:** [https://github.com/OstroCowork/git-repository/issues](https://github.com/OstroCowork/git-repository/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
