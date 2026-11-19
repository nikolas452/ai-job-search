<!-- Framework static (preserved through /reset). Skill/experience areas + career goals = tokens populated by /setup, cleared by /reset. -->

# Job Evaluation Framework

## Scoring Dimensions

| Dimension | Weight | Scale | Description |
|-----------|--------|-------|-------------|
| Technical Skills Match | 30% | 0–100 | Alignment between required/preferred skills and user capabilities |
| Experience Match | 25% | 0–100 | Relevance of work history to the role |
| Behavioral/Culture Fit | 15% | 0–100 | Match between behavioral profile and role/company culture |
| Career Alignment | 30% | 0–100 | Whether the role advances career goals and contains energizing tasks |
| Location & Logistics | — | Pass/Fail | Commute feasibility; deal-breaker if relocation required |

Weight total: 100% (Location is Pass/Fail, not weighted).

## Score Interpretation

| Range | Technical Skills | Experience Match | Behavioral Fit | Career Alignment |
|-------|-----------------|------------------|----------------|------------------|
| 80–100 | Core requirements are primary skills | Direct experience in same domain/role | Culture strongly matches preferences | Strongly aligned, clear growth path |
| 60–79 | Most match, 1–2 learnable gaps | Related experience, transferable skills clear | Mixed but mostly compatible | Good but only partially aligned |
| 40–59 | Partial match, significant upskilling needed | Adjacent experience, must make the case | Some friction areas | Decent job, doesn't build toward goals |
| 0–39 | Fundamental mismatch | Unrelated experience | Significant culture mismatch | Dead end or backwards step |

## Verdict Thresholds

| Overall Score | Verdict | Action |
|---------------|---------|--------|
| 75+ | Strong Fit | Definitely apply, tailor everything |
| 60–74 | Good Fit | Apply, address gaps in cover letter |
| 45–59 | Moderate Fit | Consider carefully, discuss with user |
| 30–44 | Weak Fit | Probably skip unless strategic reasons |
| <30 | Poor Fit | Skip |

## Posting Legitimacy (Separate Gate)

Legitimacy is assessed **separately** from the fit score above (business-rules §10,
REQ-8001). A high fit score never overrides a scam signal — a posting can be a perfect
skills match and still be fraudulent. See `08-legitimacy.md` for the verdict model
(**Verified / Caution / Suspicious**), the red-flag catalog
(`trust-safety/scam-patterns.json`), and the rules. Present the legitimacy verdict
**alongside — not inside** — the weighted fit verdict.

## Motivation Evaluation

<!-- Populated by /setup, cleared by /reset -->
Beyond skill match, evaluate whether the role's tasks will **energize** the user. This assessment feeds directly into the Career Alignment score.

**Tasks that energize:**
- Feature development on interesting projects
- Learning new technologies when the project needs them
- Refactors and migrations with freedom to modernize the solution
- Multitenant and architecture design work

**Tasks that drain:**
- Maintaining legacy projects with outdated libraries and versions that limit which solutions can be applied

Non-task factors to also evaluate: leadership style, department culture, company values, degree of autonomy.

## Location Filter Rules

| Zone | Action |
|------|--------|
| Within commute range | PASS |
| Remote with occasional office | PASS |
| Requires relocation | FAIL (deal-breaker) |
| Frequent international travel | FLAG (discuss with user) |

> **Override rule:** When Location & Logistics = FAIL, the Verdict is automatically **Poor Fit** regardless of the weighted score. Do not override this with a high score.

## Skill Match Areas

<!-- Populated by /setup — describes the candidate's self-assessed skill coverage -->
**Strong Match:**
- TypeScript / JavaScript
- React 18/19, Next.js 15 (App Router), Angular
- State and data fetching (Redux Toolkit, Zustand, SWR, RxJS, Orval + OpenAPI)
- UI and forms (Tailwind CSS, shadcn/ui, MUI v5, React Hook Form, Zod)
- Front-end authentication (Firebase Authentication, OAuth 2.0 PKCE)
- Maps and geospatial (Mapbox GL, Deck.GL)
- Multitenant architecture, lazy loading / code splitting, internationalization (next-intl)

**Moderate Match (1–2 learnable gaps):**
- Node.js / Express (BFF and REST APIs)
- MongoDB / Mongoose (queries, aggregation framework, schema design)
- Docker and Docker Compose
- CI/CD (GitHub Actions)

**Weak Match (significant upskilling needed):**
- Relational databases (SQL)
- Python
- Java
- .NET and the Microsoft ecosystem
- AWS

## Experience Match Areas

<!-- Populated by /setup -->
**Strong Experience:**
- Front-end development in production with React, Next.js and Angular (~6 years at DINOIA)
- Multitenant architecture (one codebase serving 6+ municipalities without per-client rebuilds)
- Legacy modernization and migrations (Angular monolith to lazy-loaded modules; legacy React to Next.js 15)
- Real-time and geospatial dashboards (Mapbox GL, Deck.GL, Socket.IO)

**Moderate Experience (transferable skills apply):**
- Node.js backend for own products (Express BFF with OAuth 2.0 PKCE)
- Integration of external payment gateways (3 gateways in a 3-step payment flow)
- Authentication flows (Firebase Authentication, Firebase Anonymous Auth, route-protection middlewares)

**Entry-Level / Adjacent Experience:**
- Backend REST APIs and MongoDB (personal project: Crypto Tracker)
- CI/CD and Docker (GitHub Actions, Docker Compose)
- Spec-driven development with AI tools (Claude Code, OpenSpec)

## Career Goals

<!-- Populated by /setup -->
- Become a senior full-stack developer. Currently strong in front-end and, by own assessment, not yet at senior full-stack level.
- Target Senior Front-End and semi-senior Full Stack roles as the stepping stone.
- Prefers Argentine companies that deliver digital solutions through web design and development (agencies, software factories); Spanish-speaking LATAM/Spain companies hiring remotely are also acceptable.

## Salary Benchmark Integration

> When evaluating a role, invoke `salary_lookup.py` to benchmark the target company. Usage: `python3 salary_lookup.py "<company>" --city "<city>"` (omit `--city` if no city is known). If salary data is unavailable, note "Salary data not available" in the evaluation and proceed.

## Output Format

```
## Fit Evaluation: [Company] — [Role Title]

| Dimension | Score | Weight | Notes |
|-----------|-------|--------|-------|
| Technical Skills Match | /100 | 30% | |
| Experience Match | /100 | 25% | |
| Behavioral/Culture Fit | /100 | 15% | |
| Career Alignment | /100 | 30% | |
| Location & Logistics | PASS/FAIL | — | |
| Salary Benchmark | [range / "Not available"] | — | vs. candidate expectation |

**Weighted Total:** /100
*(If Location = FAIL → Verdict = Poor Fit, skip weighted calculation)*
**Verdict:** [Strong Fit / Good Fit / Moderate Fit / Weak Fit / Poor Fit]

**Recommendation:** [one sentence]
**Proceed to draft?** [Yes / No / Discuss with user]
```

## Pre-Application Call Guidance

- Call before applying when: the posting is vague about scope, you have a specific question about the team/tech, or the fit is Moderate and a conversation could clarify
- Never call just to "check if they received your application"
- Keep calls to 5 minutes: introduce yourself, state you're applying, ask one specific question
- Note the call outcome in the tracker CSV
