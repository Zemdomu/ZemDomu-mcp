## Unreleased

### Feature

- Feature: load ZemDomu as a Cursor plugin for semantic accessibility analysis in the open project.

## 0.3.0

### Feature

- Feature: run 18 Core 2.2.0 accessibility checks (ZMD023–ZMD040) in `find_semantic_issues`, including keyboard access, ARIA, forms, dialogs, listboxes, and viewport zoom.

## 0.2.0

### Feature

- Feature: request short, line-numbered source excerpts alongside page facts and semantic accessibility findings.
- Feature: install ZemDomu as a Claude Desktop extension and choose which project folder to analyze.

## 0.1.1

### Bugfix

- Bugfix: match the GitHub organization name for official MCP Registry verification.

## 0.1.0

### Feature

- Feature: install the server from npm as `zemdomu-mcp`.
- Feature: inspect page structure and find semantic accessibility issues from workspace source files in MCP clients.
- Feature: resolve local aliases declared in the workspace root `tsconfig.json`.

### Security

- Security: limit file reads to the selected workspace and enforce analysis byte budgets.
