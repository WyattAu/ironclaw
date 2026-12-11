# Requirements: ironclaw

## Measurement tier

MS-1 of the measurement standard (audit 2026-12-09 wave 2). One row per workspace member.

| crate | tier | why | N/A items |
|-------|------|-----|-----------|
| ironclaw | T2 | assistant binary and agent control plane | none |
| ironclaw_common | T2 | shared types and utilities | MS-7 (no distributed binary), MS-12 (no telemetry) |
| ironclaw_safety | T2 | security crate: injection defence, validation, secret detection | MS-7 (no distributed binary), MS-12 (no telemetry) |
| ironclaw_skills | T2 | skill selection, scoring and management | MS-7 (no distributed binary), MS-12 (no telemetry) |
| ironclaw_engine | T2 | thread/capability execution engine | MS-7 (no distributed binary) |
| ironclaw_gateway | T2 | gateway assets, layout and widget extensions | MS-7 (no distributed binary) |
| ironclaw_tui | T2 | terminal UI | MS-7 (no distributed binary), MS-12 (no telemetry) |
