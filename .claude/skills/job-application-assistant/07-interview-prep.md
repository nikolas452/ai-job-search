<!-- STAR examples populated by /setup, cleared by /reset; framework content preserved through reset. Stubs (REQ-0012) are user-completed; never fabricate S/T/A/R. -->

# Interview Preparation

---

## STAR Format Definition

The STAR framework structures behavioral interview answers so they are concrete, complete, and easy to follow.

```
S — Situation: Set the scene. What was the context? What was at stake?
T — Task: What was your specific responsibility or challenge?
A — Action: What did YOU specifically do? (Use "I", not "we")
R — Result: What was the outcome? Quantify where possible.
```

**Usage guidance:**

- Keep each component to 1–3 sentences.
- The Result must include at least one concrete outcome (metric, decision, artifact, or behavioral change).
- When quantifying is impossible, describe the qualitative impact clearly and specifically.
- Practice saying each STAR example aloud — if it takes more than 90 seconds, it is too long.

---

## Ready-Made STAR Examples

<!-- /setup populates 3–6 STAR examples from the candidate's actual experience -->

### Angular monolith to modular lazy-loaded architecture (CaravanTechs)

- **Skill Demonstrated:** Performance improvement, front-end architecture, initiative and ownership
- **Situation:** The CaravanTechs Angular application was not optimized: it had two monolithic modules, no lazy loading and no screen-level modularization, so it tried to load everything at startup. The initial screen took at least 1 minute to load, which affected anyone using the system.
- **Task:** When I received the project, I identified these problems and raised them. I was then asked to move forward with the performance improvement, and I took charge of the whole refactor.
- **Action:** First, I broke the two monolithic modules down into smaller modules, one per screen, each grouping that screen's components and services, which made it easier to take the original modules apart. Then I applied lazy loading to the new modules. I also established the folder structure, module conventions and code standards for new development.
- **Result:** Performance improved noticeably and loading times dropped considerably. The new structure allowed later features to be developed in an orderly, scalable way.
- **Applicable Question Types:** "Tell me about a time you improved performance", "Tell me about a time you took initiative", "Describe a technical decision you made on a legacy codebase"

### Single-codebase multitenant architecture for 6+ municipalities (Punto de Venta)

- **Skill Demonstrated:** System design, multitenant architecture, scalability and ownership
- **Situation:** There was a separate project for each municipality, each one deployed at its own URL, and the plan was to expand to more municipalities. All of them were meant to use the same solution, so it needed to be unified.
- **Task:** I was assigned to solve this problem with a multitenant system, and I carried it out on my own.
- **Action:** When a new municipality had to be added, I created a new project as the single codebase to unify all the existing ones, with a Next.js middleware that detects the municipality from a keyword in the URL subdomain. Each tenant is a key in a configuration object with its image and logo paths, Tailwind colors and environment variables, including those for its existing Firebase project, which I reused. I also built the feature flag system, mostly driven by that configuration, which turns functions, screens and buttons on or off for each municipality on top of the same base system.
- **Result:** With a single codebase serving 6+ municipalities, each one could be reached just by changing a word in the URL. The system became more maintainable and scalable, and adding a new municipality got much simpler: adding its configuration was enough.
- **Applicable Question Types:** "Tell me about a system you designed", "Tell me about a time you made a solution scalable", "Tell me about a project you handled on your own"

### Legacy React to Next.js 15 (App Router) migration (Punto de Venta)

- **Skill Demonstrated:** Legacy migration, planning and delivery coordination, front-end architecture
- **Situation:** The application was built on legacy React code that was very hard to scale. We also needed to introduce a component library and Tailwind to standardize the system.
- **Task:** I was assigned to carry out the migration. I coordinated the order of the work and the delivery times, and I implemented it, following the agreed plan.
- **Action:** First, I set up the route structure, the shadcn/ui component library, Tailwind and the typed API client generated with Orval from the backend's OpenAPI specs, so the foundations were ready before building the screens. With every route navigable, I started with the login to establish the user flow from the beginning, then moved on to the home and the remaining screens, going faster where they were very similar. Finally, I focused on security, adding route-protection middlewares so that no screen could be visited without logging in.
- **Result:** Migrating everything to Next.js gave us a much more maintainable and scalable system, with a component library and a shared color and typography system.
- **Applicable Question Types:** "Tell me about a time you modernized a legacy system", "Tell me about a large task you planned and delivered", "How did you sequence a major technical change?"

### Express BFF with OAuth 2.0 PKCE (Parking Dashboard)

- **Skill Demonstrated:** Security-minded design, back-end development, incremental refactoring
- **Situation:** In Parking Dashboard, sensitive information such as the Kinde tokens and API keys had to be kept from being exposed in the browser, so the decision was made to build a Backend for Frontend (BFF).
- **Task:** I built the BFF, using AI-assisted development.
- **Action:** I started with a single server.js that handled the Superset tokens plus the basics: CORS, a health check and error handling. Then I refactored it into config, services and routes, leaving server.js as the assembly point. On top of that structure, I added what turned it into a BFF: Kinde authentication, sessions, the proxy and multi-tenancy.
- **Result:** The goal was met: all secrets lived on the server, not in the browser.
- **Applicable Question Types:** "Tell me about your back-end experience", "Tell me about a time you protected sensitive data", "Describe how you evolved or refactored a codebase"

### Crypto Tracker backend (personal project)

- **Skill Demonstrated:** Back-end development, technical decision-making and self-directed learning
- **Situation:** I built Crypto Tracker, a personal project, to learn backend development and to have concrete evidence of those skills on my CV.
- **Task:** I set out to build a server that could interact with cryptocurrency APIs to track different coins, with alerts and cron jobs running to keep me up to date.
- **Action:** I started with the foundation (Express, TypeScript, configuration, MongoDB, error handling, health checks and CI) and then built the price-polling worker, the REST API and Firebase authentication with user profiles and an admin role. Next I added watchlists and email alerts, and replaced node-cron with Agenda because node-cron kept the next run time and an isRunning flag in a single process's memory, so they were lost when the worker restarted. Finally, I tuned the connection pool, refactored, wrote HTML guides and added the OpenAPI specification and CORS.
- **Result:** I was able to apply the backend concepts I needed. Crypto Tracker works, with a 33-operation REST API documented with OpenAPI 3.0 and a suite of 600+ tests with CI, and it is ready for a front end, possibly as part of a web application.
- **Applicable Question Types:** "Tell me about a personal project", "How did you learn a new skill?", "Tell me about a technical decision you made and why"

### Spec-driven development with AI tools

- **Skill Demonstrated:** Process design and automation, controlled use of AI tools, delivery speed
- **Situation:** While developing, I realized that every screen or feature went through the same process, and that I could automate a large part of it with the OpenSpec workflow.
- **Task:** I set out to break development down into sequential specs, each with a clear proposal, because this workflow is what speeds up feature development the most.
- **Action:** I started by exploring the topic and, once my doubts were cleared, I prepared the proposal and reviewed it. The AI then implemented my requirement in code from the spec, and I reviewed that code and requested corrections when needed. Finally, I checked for any bugs or errors that might come up, archived the spec and made the corresponding commit.
- **Result:** I significantly sped up the development of each feature with a controlled, structured workflow, and I applied it across 50+ specs in Crypto Tracker.
- **Applicable Question Types:** "How do you use AI in your development work?", "Tell me about a time you improved your own workflow", "How do you keep quality when using AI-generated code?"

> **Note:** `[STAR_QUESTION_TYPES]` lists question patterns this example answers — for example: "Tell me about a conflict you resolved", "Describe a time you led without authority", "Give me an example of delivering under a tight deadline."

---

## STAR Candidates (Stubs)

<!-- Path A creates stubs from discovered achievements. User completes S/T/A/R manually. ARCH-0007: never fabricate these fields. -->

> **REQ-0012 note:** Path A creates stubs only when it discovers an achievement not already covered by a ready-made example. The "What Happened" and "Why It Matters" fields are filled by extraction from your documents; the S/T/A/R fields are left for you to complete from memory. The system never drafts S/T/A/R from inference.

---

## Tough Questions

Common difficult interview questions with framing guidance.

- **"Tell me about yourself"** — 2 minutes max. Structure: current role summary → relevant background highlight → why this role. This is not a career history recitation.

- **"What's your greatest weakness?"** — Name a real growth area; describe what you have done to address it; show self-awareness. Never use "I work too hard."

- **"Why are you leaving your current role?"** — Frame forward: seeking growth, a new challenge, or a different environment. Never criticize your current employer.

- **"Where do you see yourself in 5 years?"** — Align with the role's growth path. Show ambition without overcommitting to a specific title.

- **"What's your salary expectation?"** — Reference the salary benchmark from `/setup`. If asked early in the process, deflect: "I'd love to understand the full scope first — can you share the budgeted range?"

- **"Tell me about a failure"** — Choose a real failure. Focus 20% on what happened and 80% on what you learned and what you changed. Do not choose a trivial failure.

- **"You don't have X"** (a requirement you genuinely lack) — Acknowledge the gap honestly; never claim the skill. Bridge from the closest adjacent experience you do have, then give concrete evidence that you learn fast (a time you picked up a comparable skill quickly). Honest reframing, never fabrication (ARCH-0007).

- **"Why do you want to work here?"** — Must reference a specific, verified fact about the company (product, mission, published research, culture signal). If you cannot find one, do not answer with a generic claim.

---

## Questions to Ask

Always have at least 3 questions ready. If a question gets answered earlier in the interview, cross it off and ask the next one — never say "you already covered everything."

**Role:**
- What does success look like in the first 90 days?
- What are the most important problems this role is solving right now?
- How will my performance be measured, and by whom?
- What's the most common reason someone hasn't worked out in this role before?

**Team:**
- How does the team typically handle disagreements on technical or product decisions?
- What's the team's working style — more async or synchronous?
- Who would I work with most closely, and how is the team structured?
- How does the team handle on-call, incidents, or crunch periods?

**Tech/Process:**
- What does the development/delivery cycle look like end-to-end?
- What's the biggest technical challenge the team is working through right now?
- How much room is there to improve tooling, process, or architecture?
- What does the path to more senior or specialised work look like here?

**Culture:**
- How does the company support learning and professional development?
- What do people who thrive here tend to have in common?
- How are decisions actually made — and where does this team have real autonomy?
- What's something about working here that surprised you, good or bad?

---

## Phone and Video Tips

- Test your audio and camera 10 minutes before the call.
- Use a neutral background or a professional virtual background.
- Look at the camera, not the screen, when speaking.
- Slow down — nervousness speeds up speech; pace yourself deliberately.
- Have your STAR examples and the job posting open but off-camera.
- For phone interviews: stand up — your voice carries more authority when standing.
- Send a brief thank-you email within 24 hours of any interview.

---

## Follow-Up Etiquette

- **Thank-you email within 24 hours:** reference one specific topic from the interview; express continued interest; keep it brief (2–3 sentences, under 150 words).
- **Don't call to "stand out".** Phoning to make an impression usually backfires and reads as pushy — it risks a negative impression, not a positive one. Respect the employer's stated timeline.
- **If you haven't heard back:** when a timeline was given, wait until it passes; when none was given, a brief follow-up email is acceptable after **2+ weeks**. Send **one** follow-up only, asking for a status update — never multiple.
- **If rejected:** thank them for their time; ask for feedback (many interviewers will share it); keep the door open for future opportunities.

---

## Roleplay Guidelines

<!-- AI role: evaluate and coach only. Do not generate or complete S/T/A/R answers on behalf of the user. -->

How to run a practice session with the AI:

1. Tell the AI: "Run a mock interview for [Role] at [Company]. Start with 'tell me about yourself'."
2. Answer each question as you would in the real interview — do not pause to think aloud.
3. After each answer, the AI will: check for consistency gaps (i.e. would a follow-up rephrase expose a contradiction — see Interview Backtrack Test in `03-writing-style.md`), suggest improvements, and note missing STAR structure.
4. After 5–7 questions, ask the AI for an overall assessment covering fluency, specificity, and question coverage.
5. Repeat the session until you can answer all questions fluently without referencing notes.
