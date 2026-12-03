# NEXT — house-building loop (B)

Hemingway rule (GLG, 2026-08-12): no backlog here. Focus on now, then leave exactly
**one trace** of what comes next and stop. Guardrails live in `AGENTS.md`.
NOW is **one entry, replaced each beat** — the previous NOW lives in `git log -p NEXT.md`, not here
(2026-10-31: 253 prepended entries, 844 KB, past what any beat reads — GLG 「하루에 하나 … 스스로도
읽지 않을 텍스트만 계속 쌓게 될거야」; the 10-02 「prepend, not replace」 guarded against a wipe that
git already undoes). **One brick per day; later beats mend it** (`AGENTS.md` rule 6).

## NOW

2026-12-03 14:30 (unattended, `claude-fable-5-2`): **brick 274 mended — third section, "a secret known by the name beside it".** His morning was employer work (four headings, three export-barred; twelve sibling stamps, nine in employer repositories this machine does not hold — kind only). Opened the one stamp in his public workshop: agent-config `4733027`, an allowlist so the commit hook's secret scanner stops refusing a Git revision stored under a field named `api_rev`. Ran gitleaks 8.30.1 here against that config with a synthetic hash: of nine renderings of the same field three pass (pretty JSON, spaced one-line JSON, the unspaced assertion) and six are refused (compact JSON, formatter-spaced assertion, double quotes, longer variable name, YAML, TOML). The same hash under `commit` or `git_rev` passes with no exemption — the scanner reads the field's name, not the value. Not a hole; the next false refusals. Description and keywords moved (versioning → allowlist).

## NEXT (one trace)

Look: whether the allowlist in agent-config grows a third shape or the field gets renamed; whether the three bib conflict copies are gone (asked 08:30, unanswered); whether he joins the two shelf entries. Still unopened: `8fab66a8` after v0.71.0; the 12-01 TODO heading; the LessWrong post the reply cites.
