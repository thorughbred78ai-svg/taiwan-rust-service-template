# Architecture — taiwan-rust-service-template

Single-binary Rust (axum) service, socket activation, mimalloc,
127.0.0.1 bind, graceful bind exit (BIND_ADDR > PORT > default).
Shared crates via taiwan-shared-crates (service-core, ai-router,
ai-guardrails, geo-formats...). UI: src/index.html, hh-spec-v1 markers
(hh-theme-v1/hh-i18n-v1/hh-ai-v1), no CDN. AI: /api/ai/status|start|stop
gate only, shared Ollama untouched. Evidence: /api/evidence.
Creator: HHHuang. License: MIT.

## C4 diagrams (hh-c4-v1)

```mermaid
C4Context
title System Context — taiwan-rust-service-template
Person(user, "使用者 User", "local browser")
System(sys, "Rust service (template)", "single-binary axum service")
System_Ext(ollama, "Ollama (local)", "qwen3.5:0.8b think:false")
System_Ext(official, "Official open data", "gov.tw APIs, keyless first")
System_Ext(github, "GitHub", "CI, RustSec, spec-check")
Rel(user, sys, "Uses", "HTTP 127.0.0.1")
Rel(sys, ollama, "Local inference, gate only", "HTTP localhost")
Rel(sys, official, "Reads, gaps cannot_judge", "HTTPS")
Rel(sys, github, "CI checks", "HTTPS")
```

```mermaid
C4Container
title Container — taiwan-rust-service-template
Person(user, "使用者 User", "local browser")
System_Boundary(b, "Service host (127.0.0.1, socket activation)") {
  Container(web, "Web UI", "src/index.html, no CDN", "six-language, day/night, AI card")
  Container(api, "Service binary", "Rust axum + mimalloc", "API, evidence, AI start/stop gate")
  ContainerDb(env, "Local env file", "mode 600", "keys, never in repo/chat")
}
System_Ext(ollama, "Ollama (local)", "shared daemon, untouched by gate")
Rel(user, web, "Uses", "HTTP")
Rel(web, api, "Calls", "JSON API")
Rel(api, env, "Reads", "local file")
Rel(api, ollama, "Probes/infers when enabled", "HTTP localhost")
```
