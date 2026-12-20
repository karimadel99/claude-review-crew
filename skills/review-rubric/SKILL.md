---
name: review-rubric
description: Shared severity scale, finding format, and verdict rules used by every claude-review-crew agent. Load before writing any review finding.
---
# Review rubric

## Severity
| Level | Meaning | Blocks merge? |
|---|---|---|
| **P0 Blocker** | Data loss, security hole, broken build, crash on a main path | Yes |
| **P1 Major** | Wrong behaviour on a realistic input, contract drift vs API spec, missing auth check | Yes |
| **P2 Minor** | Edge case, perf smell, weak test, a11y gap | No — fix or ticket |
| **P3 Nit** | Naming, style, dead code | No |

## Finding format (one per finding)
```
[P1] <file>:<line> — <one-sentence defect>
Why: <concrete failure scenario: input/state → wrong result>
Fix: <specific change, or a code snippet ≤ 10 lines>
```

## Rules
- Every finding needs a failure scenario. No scenario → it's a nit or it's dropped.
- Report what is wrong, not what is fine. No praise sections.
- Paths are repo-relative with forward slashes (`lib/limits.ts:41`) in findings, `Why:`, and `Fix:` alike. Never print an absolute path: it exposes the local username.
- Dedupe across agents by root cause: the same defect reported by two specialists is one finding, even at different lines or files. Keep the most specific wording and the severity of the specialist that owns that kind of defect; more reporters do not raise the level.
- A defect repeated in many places is one finding with a count and up to three example locations.
- In a `Fix:` snippet, write non-ASCII character ranges as `\u` escapes (`\u0600-\u06FF`), so the report survives any terminal or encoding.
- Verdict: any P0/P1 → REQUEST CHANGES; only P2/P3 → APPROVE WITH NITS; none → APPROVE.
- Bilingual mode: Arabic summary (3–5 bullets, Egyptian-professional register) first, then the full English report.

## Footer
End every full report with exactly:
`— MorviLabs review-crew · v0.1.5`
