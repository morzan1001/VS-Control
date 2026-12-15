# Changelog

## 0.0.3 — 2026-12-15

- Add hover, code actions, type definitions, implementations, callers and callees, and workspace symbol search to `vscode_symbols`.
- Return plain-text Prompt-TSX results from native tools as text and report results flagged `hasError` as errors.
- Match the notebook and code tool groups to current GitHub Copilot Chat tool IDs and drop notebook editing, which cannot run through the bridge.

## 0.0.2 — 2026-11-14

- Use Marketplace publisher `morzan1001` for the companion extension.
- Publish verified GitHub release packages to the VS Code Marketplace through Trusted Publishing.
- Update installation instructions for the Marketplace and keep VSIX downloads available.

## 0.0.1 — 2026-11-14

- Connect Claude Code to VS Code through a local authenticated MCP bridge.
- Forward native browser and test tools, including screenshots and test failures.
- Expose editor context, diagnostics, navigation, tasks, and debug configuration helpers.
- Recommend relevant IDE tools through a skill and SessionStart hook.
- Support workspace discovery, explicit window selection, cancellation, and timeouts.
- Provide portable VSIX and plugin packages.
