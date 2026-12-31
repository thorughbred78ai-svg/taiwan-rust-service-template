# Spec compliance — taiwan-rust-service-template

- Spec: `hh-spec-v2 (v1 accepted)` (canonical: taiwan-shared-crates/docs/UNIFIED-SPEC.md)
- Kind: web-rust (adoption template for the 56-repo suite)
- Implemented: hh-theme-v1 day/night, hh-i18n-v1 six-language (partial,
  labelled), hh-ai-v1 status card + start/stop gate, >=85C/>=90C guards,
  evidence labels, header rules, spec-check CI.
- Verify: `python3 scripts/check_unified_spec.py .`
- Limits: derived services must re-check applicability (GIS tiles,
  PMTiles, offline) and record exceptions; screen confirmation pending.
Creator: HHHuang. License: MIT.
- v2: international-first mapping, deploy_check.py, migration window (new items WARN).
- A11y target: WCAG 2.2 AA (documented target, not a conformance claim).
- hh-spec-v5 adopted: personal data protection (hh-pii-v1), docs/PERSONAL-DATA-PROTECTION.md, scripts/check_pii.py in verification gate; derived services apply the checklist at their next revamp.
- hh-c4-v1 adopted: C4 + Mermaid architecture diagrams (docs/ARCHITECTURE-C4.md; L1 Context + L2 Container in ARCHITECTURE.md; checker c4:* WARN in migration window).
- hh-benchmark-v1 adopted: docs/MODEL-BENCHMARK.md guide; benchmark: n/a — template ships no model; a derived service adding any model (ML/AI/simulation/heuristic score) must add a benchmark record before release; checker benchmark:* WARN in migration window.
