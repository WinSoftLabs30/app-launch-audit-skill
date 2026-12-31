# Vibe-Coded App Launch Audit — manual edition

[![skills.sh](https://skills.sh/b/WinSoftLabs30/app-launch-audit-skill)](https://skills.sh/WinSoftLabs30/app-launch-audit-skill)


Free agent skill. Audit a vibe-coded JS/TS app by hand before launch: 11 checks, a 0-100
score with exact weights and bands, and a findings report with `file:line` evidence and a
fix per row. No scripts, no network.

## Why

An AI agent can get an app working on localhost in an afternoon. The launch blockers are
what it did not think about: a server key read in a `'use client'` file, a `.env.local`
missing from `.gitignore`, an AI route with no rate limit, a database route with no auth
check, no `error.tsx`, no tests. This skill turns your agent into the reviewer who walks
the same 11 rules every time and writes the same report shape.

## What it does

1. Scopes one app root (Next.js, Vite, Expo or plain JS/TS), lists what it read and skipped
   (`node_modules`, `.git`, build output, minified files, binaries).
2. Checks **critical** (25 pts each): secret-shaped literals in seven common key families
   and non-public `process.env` reads in client files (`secret-in-client-code`); real
   `.env*` files on disk that `.gitignore` does not ignore (`env-committed`).
3. Checks **high** (12 pts): API routes calling an AI SDK with no rate-limit or token-cap
   hint (`ai-route-unprotected`).
4. Checks **medium** (6 pts each): env vars missing from `.env.example`
   (`env-example-missing`), DB routes with no obvious auth call (`auth-review`, "verify by
   hand"), app router pages with no `error.tsx` (`missing-error-loading-states`), no tests
   or `test` script (`missing-tests`), no `.gitignore` (`gitignore-missing`).
5. Checks **low** (2 pts each): TODO/FIXME/XXX/HACK comments, `console.log(`, `debugger`,
   lorem ipsum, placeholder domains (`placeholder-leftovers`); `<img>` without `alt=`,
   dead `#` and script links (`a11y-basics`); framework config with no `build` script
   (`build-script`).
6. Scores the reported findings, writes the report (verdict, counts, findings table, top 5
   fixes, "What was not checked", "No code was changed."), and never copies a secret.

## Scoring at a glance

| Severity | Points | Rules |
| --- | ---: | --- |
| critical | 25 | `secret-in-client-code`, `env-committed` |
| high | 12 | `ai-route-unprotected` |
| medium | 6 | `env-example-missing`, `auth-review`, `missing-error-loading-states`, `missing-tests`, `gitignore-missing` |
| low | 2 | `placeholder-leftovers`, `a11y-basics`, `build-script` |

Start at 100, subtract per reported finding, cap 3 findings per rule, floor 0.
Bands: **Ready** 90+, **Almost** 75+, **Needs work** 50+, **Not safe yet** under 50. A
critical finding blocks launch whatever the score.

## Install

```
npx skills add WinSoftLabs30/app-launch-audit-skill
```

Copy `SKILL.md` into your agent's skills folder, for example
`.opencode/skills/vibe-coded-app-launch-audit/SKILL.md` (OpenCode) or
`.claude/skills/vibe-coded-app-launch-audit/SKILL.md` (Claude Code). Your agent reads it
when you ask for a pre-launch audit. No install, no API keys.

## Use

Ask in plain words, from the app folder:

- "Audit this app before I deploy it. Tell me what still blocks launch."
- "Score my Next.js app for launch blockers and give me the top fixes in point order."
- "Check whether I'm about to ship a leaked key, a committed env file or an unprotected
  AI route."

The agent reads the code, applies the 11 rules, writes the report and lists what it did
not check. Fixes come after the report.

## Manual vs paid

This free edition is the hand-run method: the agent reads the files and follows the
checklist. The paid **Vibe-Coded App Launch Audit** by WinSoftLabs adds the deterministic
CLI (`node src/index.ts audit --dir <app> [--json] [--min-score 90] [--out report.md]`),
JSON output, a CI gate, clean and risky fixtures, sample outputs and a 158-test suite. Same
rules, weights and report shape. Upgrade for the identical score every run and a CI exit
code.

Paid edition on Agensi: [Vibe-Coded App Launch Audit](https://www.agensi.io/r/WINSOFTLABS30?to=/skills/vibe-coded-launch-audit-0-100-score-before-you-ship).

## Honest limits

- Manual review only: no build, typecheck, runtime test or dependency CVE scan.
- `auth-review` and `ai-route-unprotected` match common helper and SDK names; custom names
  are invisible, a hint keyword in a comment silences a check, and a present auth call
  does not prove auth is correct or scoped to the user.
- Secret detection is pattern-based over seven families; it misses plain config passwords,
  dynamic env reads and anything in git history, and does not inspect env file contents.
- `missing-tests` accepts any non-empty `test` script. Accessibility is only `<img>` alt
  text and two dead-link patterns, not WCAG. Manual runs vary by agent.

## License

MIT No Attribution — see `LICENSE`. Copyright 2026 WinSoftLabs.
