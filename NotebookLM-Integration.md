# Google NotebookLM Deep Research & Living Ground Truth

## Living Memory (Three Bullets)
• Live AI synthesis backed by verified ground truth citations (`[cite: x, y]`).
• DBSC and origin-bound OSID cookie partitioning for seamless Chromium BrowserBridge fallback.
• Autonomous research pipeline (`aegis nlm:research`) generating architectural criteria directly into Wiki.

## 🔬 Google NotebookLM Integration

### 1. Deep Research Engine
`aegis nlm:research "<topic>" [fast|deep]` initiates automated research inside Google NotebookLM, queries web and document sources, synthesizes architectural patterns, and stages the research note directly into GitHub Wiki.

### 2. Device Bound Session Credentials (DBSC) Resolution
Google enforces partitioned cookies between `notebook.google.com` (Origin Session ID `OSID`) and `.google.com`. Aegis injects origin-scoped cookies with `secure: true`, guaranteeing authenticated `pli=1` session access.

_Published to Aegis Living Memory on: 2026-10-22T20:18:18.574Z_