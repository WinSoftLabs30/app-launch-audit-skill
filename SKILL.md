---
name: Vibe-Coded App Launch Audit (Manual Edition)
description: Audit a vibe-coded JS/TS app by hand before launch. Apply 11 launch rules, score 0-100 with the exact rubric and bands, and write a findings report with file:line evidence and a fix per row. Use before deploying an AI-built app.
---

# Vibe-Coded App Launch Audit (manual edition)

Read the app folder, change nothing, apply the 11 rules, score the reported findings,
write the report below. No scripts.

## Scope

- One app root per run (folder with `package.json`, `app/`, `pages/` or `src/`). Skip
  `node_modules`, `.git`, `dist`, `build`, `.next`, `out`, `coverage`, `vendor`, symlinks,
  binaries, `*.min.*`, single-line bundles >20 KB at >500 chars/line.
- Read `.ts .tsx .js .jsx .mjs .cjs .mts .cts .html .htm .vue .svelte .json .yaml .yml
  .toml .gitignore .env.example` and root env file names (never values). Count files read
  and entries skipped.
- Finding = `rule`, `severity`, `file`, `line`, `message`, `fix`. Report at most **3
  per rule** (first in path order); say in the message when more exist.

## The 11 checks

### Critical (25 pts each)

**1. `secret-in-client-code`** — (a) secret-shaped literal in source/config (code,
templates, json/yaml/yml/toml; never env files): OpenAI-style `s` `k` dash + 20+ of
`[A-Za-z0-9_-]`; Stripe live/test secret or restricted prefix + 16+ alnum; GitHub
`gh[pousr]_` or `github_pat_` + 20+ of `[A-Za-z0-9_]`; AWS key ID (`A` `K` `I` `A` or `A`
`S` `I` `A` + 16 uppercase/digit); private-key block header (5 dashes, `BEGIN`, optional
`RSA/EC/DSA/OPENSSH/PGP/ENCRYPTED`, `PRIVATE KEY`, 5 dashes); Slack `xox[baprs]-` + 10+
token chars; Bearer (any case) + space + 24+ of `[A-Za-z0-9._~+/-=]`. Report family +
`file:line` only. **Never copy the value** anywhere: "Possible <family> literal in source.
The value was redacted and never printed." (b) a `'use client'` / `"use client"` file
(leading comments ok) reads `process.env.X` or `process.env['X']` where `X` lacks
`NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_`: one finding per var per file; any other name
(incl. `NODE_ENV`) is non-public. Fix: remove the literal, rotate the key if ever real or
committed, read it from a server env var; for a client read use a public prefix only if
safe, else move it server-side.

**2. `env-committed`** — real env file at root not ignored by `.gitignore`. Real = `.env`
or `.env.<suffix>` except suffixes `example`, `sample`, `template`, `dist`, `defaults`,
`schema`. Root-basename matching: skip blanks/`#`; `!` negates, last match wins; strip one
leading and one trailing `/`; skip patterns still containing `/`; `*` = any run, `?` = one
char. `.env` covers only `.env`; `.env.*` covers `.env.local` not `.env`; `.env*` covers
all; `*.local` covers `.env.local`. No `.gitignore` = all unignored. One finding per file.
Fix: add `.env*` to `.gitignore`, `git rm --cached <file>` and rotate keys it held.

### High (12 pts each)

**3. `ai-route-unprotected`** — API route mentions an AI SDK, no rate-limit/token-cap hint.
API route = `app/api/**/route.*` (also under `src/`), `pages/api/**`, or a non-test code
file exporting async `POST` (`export async function POST`, or a `POST` const using
`async`). AI hints (case-insens.): `openai`, `anthropic`, `@ai-sdk`, `generateText`,
`streamText`, `chat.completions`, `messages.create`. Limit hints (case-insens., any one in
the file clears it): `rateLimit`, `ratelimit`, `upstash`, `maxTokens`, `max_tokens`. One
finding per route at the first SDK mention. Fix: rate-limit per user/IP and cap tokens.

### Medium (6 pts each)

**4. `env-example-missing`** — refs in non-test code: `process.env.X`,
`process.env['X']`, `import.meta.env.X`, `import.meta.env['X']`; ignore `NODE_ENV` and
Vite built-ins `MODE/DEV/PROD/SSR/BASE_URL`. No refs = no finding. No `.env.example` = one
finding naming all vars. Else parse non-comment `[export ]NAME=...`; one finding per
missing var at `.env.example:1`, naming it + first code `file:line`. Fix: add `NAME=` with
a comment, no real value.

**5. `auth-review`** — API route (rule 3) touches a DB client, no obvious auth call. DB
hints (case-insens.): `supabase`, `prisma`, `drizzle`, `mongoose`, `firebase`, word `db` +
dot. Auth hints (case-insens.): `getUser`, `getSession`, `auth()`, `currentUser`,
`verifyToken`, `requireAuth`, `clerk`. One finding per route at the first DB mention: "API
route touches a database client with no obvious auth check, verify by hand." Fix: call the
auth helper before any query and scope rows per user or tenant. Read the route first.

**6. `missing-error-loading-states`** — Next app router pages exist (`page.<ext>` under
`app/`, incl. `src/app/` and route groups) and no `error.<ext>` or `global-error.<ext>`
under `app/`. One finding at the first page. Fix: add `app/error.tsx` (and `loading.tsx`
for slow routes).

**7. `missing-tests`** — no test file (`*.test.*`, `*.spec.*`, anything under `__tests__/`)
and no non-empty `test` script in `package.json`. One finding at `package.json:1`. Fix:
add a smoke test + `test` script, or record the manual checks.

**8. `gitignore-missing`** — no root `.gitignore`. One finding at `.gitignore:1`. Fix:
ignore `node_modules/`, `.env*`, `.next/`, `dist/`, `build/`, `coverage/`.

### Low (2 pts each)

**9. `placeholder-leftovers`** — non-test code only (`.ts .tsx .js .jsx .mjs .cjs .mts
.cts`); one finding per kind at its first location; message = count + up to 3 first
locations: TODO/FIXME/XXX/HACK comment (any case; line has `//` not preceded by `:`, `/*`,
or leading `*`); `console.log(` calls (count all); `debugger`; `lorem ipsum` (any case);
the standard `example` domain + top-level suffix (any case). Fix: remove them, file or
finish TODOs, replace dead links.

**10. `a11y-basics`** — non-test source/templates: `<img ...>` (may span lines; report the
`<img` line) without `alt=`; `href="#"` or `href='javascript:void(0)'`. One finding per
occurrence in file order. Fix: real `alt` (`alt=""` if decorative) and real links.

**11. `build-script`** — root framework config exists and `package.json` lacks a non-empty
`build` script (or no `package.json`). Configs: `next|vite|vue|svelte|nuxt|astro|remix|
webpack|rspack|parcel|expo|metro|app` + `.config.<js/ts variant>`, or `app.json` with
`"expo"`. One finding at `package.json:1`. Fix: add `"build"` (`next build`, `vite build`,
`nuxt build`, `astro build`, `expo export`) and run it once.

## Scoring rubric

Start at 100, subtract per **reported** finding the points below, floor 0. No rounding.
Counts = reported findings by severity.

| Severity | Points | Rules |
| --- | ---: | --- |
| critical | 25 | `secret-in-client-code`, `env-committed` |
| high | 12 | `ai-route-unprotected` |
| medium | 6 | `env-example-missing`, `auth-review`, `missing-error-loading-states`, `missing-tests`, `gitignore-missing` |
| low | 2 | `placeholder-leftovers`, `a11y-basics`, `build-script` |

Bands: **Ready** 90+, **Almost** 75+, **Needs work** 50+, **Not safe yet** <50. Critical
findings block launch anyway. Sort by severity, rule order, file, line. Escape `|` as
`\|` and newlines as spaces in table cells. No timestamps.

## Report template

```markdown
# Vibe-Coded App Launch Audit — <app dir>

Verdict: <Band> — <score>/100.
Counts: <c> critical, <h> high, <m> medium, <l> low (<total> finding(s)). Checked <n> file(s), skipped <k>.

## Findings

| Severity | Rule | Where (file:line) | What | Fix |
| --- | --- | --- | --- | --- |
| critical | `secret-in-client-code` | `app/dashboard/page.tsx:5` | <what> | <fix> |

## Top 5 fixes by points

1. **`<rule>`** — <points> pts from <count> finding(s): <fix>

## What was not checked

- Runtime behaviour: whether the app loads, renders, or handles errors.
- Network calls: whether endpoints answer and keys are valid.
- Dependency CVEs and outdated packages.
- Whether server-side auth is correct and scopes rows per user or tenant.

No code was changed.
```

Clean case: under `## Findings` write `No findings. The scanned files have no launch
blockers under these rules.`; under top fixes write `No fixes needed: nothing in the
scanned files lost points.` Top 5 fixes sum points per rule and take the top five (points,
then rule order).

## Hard rules

- Never print a secret value, even partially, in chat, a report or a file. Report family +
  `file:line` only. If the user pastes a real key, tell them to rotate it.
- Do not edit the app during the audit; read-only unless the user asks for fixes after.
- Do not invent findings, files, lines or scores. Not a JS/TS app? Say so. No network
  calls; never install dependencies to make a check pass.
- `auth-review` means "no obvious auth check, verify by hand".
- Never omit a critical finding, round the score up, or hide the 3-per-rule cap. Never
  call an app "safe to launch"; state what was not checked on every hand-off.

## Honest limits

- Static manual review only: no build, typecheck, runtime test or CVE scan.
- `auth-review` and `ai-route-unprotected` match common helper/SDK names: custom names are
  invisible, a hint keyword in a comment silences a check, a present auth call does not
  prove auth is correct.
- Secret detection is pattern-based over seven families; it misses plain config passwords,
  dynamic env reads and git history, and skips env files.
- `.env.example` checks are name-based; `missing-tests` accepts any non-empty `test`
  script; accessibility is only `<img>` alt text and two dead-link patterns, not WCAG.

## Paid edition

The paid **Vibe-Coded App Launch Audit** by WinSoftLabs automates this checklist: a CLI
(`node src/index.ts audit --dir <app> [--json] [--min-score 90]
[--out report.md]`) walks the files, applies the same 11 rules and weights with the
3-per-rule cap, redacts secret values, prints Markdown or JSON, and exits 2 below
`--min-score`. Ships with clean and risky fixtures, sample outputs and 158 tests; no API
keys, no network. Ask the creator on Agensi for it.
