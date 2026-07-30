# KNOWLEDGE BASE
## Foldable Car Sunshade

## Reusable Patterns

- Evidence-first design: use reference photographs to override assumptions in the RFQ.
- Parameter-driven CAD: never hard-code uncertain dimensions; keep them in the Parameter Register.
- Design-intent gating: add a `DESIGN_INTENT.md` at the top of a handoff package to prevent redesign drift.
- Package versioning: clearly mark historical RFQ as `03_RFQ_REFERENCE` and use engineering spec as primary source.

## Lessons

- CAD tools were unavailable; a CAD-ready specification package is a viable interim deliverable.
- OS artifact cleanup (`.DS_Store`, `__MACOSX`, `._*`) is required before creating release ZIPs.
- Manifest + extraction validation prevent broken or incomplete deliveries.

## Reference

- Originating session: `.ai/LOGS/session-2026-07-30.md`
