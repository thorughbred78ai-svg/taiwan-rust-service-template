# Spec compliance — taiwan-rust-service-template

- Spec: `hh-spec-v1` (canonical: taiwan-shared-crates/docs/UNIFIED-SPEC.md)
- Kind: web-rust (adoption template for the 56-repo suite)
- Implemented: hh-theme-v1 day/night, hh-i18n-v1 six-language (partial,
  labelled), hh-ai-v1 status card + start/stop gate, >=85C/>=90C guards,
  evidence labels, header rules, spec-check CI.
- Verify: `python3 scripts/check_unified_spec.py .`
- Limits: derived services must re-check applicability (GIS tiles,
  PMTiles, offline) and record exceptions; screen confirmation pending.
Creator: HHHuang. License: MIT.
