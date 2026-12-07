# Wizzbee

AI practice and marking for primary schools: pupils practise what the class was actually taught, and Claude marks written answers against the teacher's memo.

**Client:** In-house product, Grinaker Technologies · **Role:** Product owner, architect & engineer · **Year:** 2026 · **Status:** Live parent pilot; multi-school version in build

## The problem

Written work is where pupils learn the most and teachers have the least time. Practice apps mark multiple choice well, but they don't mark written answers against what the class was actually taught — and parents and schools rightly hold children's data to a high standard.

## What I did

- Built practice from what the class was actually taught, with versioned content pinned to every attempt, so any mark can be traced to the exact content version it was given on.
- Designed the marking loop around calibration and safe failure: names are removed before every model call, marks show as "AI marked, being checked" until they are calibrated against teacher marks on real papers, and spend is capped per month.
- Designed privacy, identity and auditability for children's data: parent sign-in by emailed one-time code behind an allowlist, consent gated by notice version, a separate teacher session with an access-log row on every roster read, answer text deleted 7 days after marking, and analytics keyed to random IDs only.
- Chose one shared database scoped by school over one database per school to keep migrations and cost low at pilot scale, backed by school isolation tests and a recorded trigger to revisit at 5 GB or 50 schools.
- Ran the build spec-first with ADRs, each spec and build cleared by an independent AI judge before merge.

## Outcome

- Parent pilot ran in November 2026.
- Multi-school tenancy, consent and retention jobs, a roster access log and WCAG 2.2 AA checks at three screen widths in CI are in place; teacher sign-in is built behind a feature flag, off until rollout.

**Built with:** Next.js, TypeScript, Cloudflare Workers, D1 / Prisma, Anthropic API, Playwright
