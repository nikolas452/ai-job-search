<!--
  Template — /setup (Step 4 / REQ-0015) replaces [UPPER_SNAKE_CASE] tokens with
  your search preferences. Re-run with `/setup --section search` to regenerate.
  Edit this file directly any time. Read by the job-scraper skill on every scrape.
  Schema: data-requirements §9 and §17.
-->

# Search Queries

## Search Sites

<!-- Job portals to search, most-preferred first. /setup fills from your choices. -->
- LinkedIn Jobs
- Get on Board
- Bumeran
- Computrabajo
- ZonaJobs

## Date Filter Rule

Only consider postings published in the **last 14 days**, or whose application
deadline has not expired.

---

## Priority 1 — Primary Role Direction

<!-- Strongest match: your main target role + key skill in your ideal location. -->
- "Senior Front-End Developer" Santa Fe
- "Senior Front-End Developer" "React" remoto Argentina
- "React Developer" Santa Fe
- "Next.js Developer" "TypeScript" remoto Argentina
- "Angular Developer" "TypeScript" remoto Argentina

## Priority 2 — Domain Expertise

<!-- Vertical-specific queries combining your role with domain keywords. -->
- "Front-End Developer" "multitenant" remoto Argentina
- "multitenant" "React" Argentina
- "geoespacial" "TypeScript" Argentina
- "mapas" "React" Argentina

## Priority 3 — Adjacent Role Pivots

<!-- Broader career directions your skills also fit. -->
- "Full Stack Developer" "semi-senior" remoto Argentina
- "Full Stack Developer" "Node.js" "React" Argentina
- "Software Engineer" "TypeScript" remoto Argentina
- "Software Engineer" Web "React" Argentina

## Priority 4 — Wider-Net Broad Queries

<!-- Catch-all queries to surface postings the targeted searches miss. -->
- "TypeScript" Argentina
- "React Developer" remoto Latinoamérica
- "React Developer" remoto España
- agencia "desarrollo web" "React" Argentina
- "software factory" "Next.js" Argentina
- "soluciones digitales" "desarrollo web" Argentina

---

## Location Filter Tiers

| Tier | Zone | Treatment |
|------|------|-----------|
| Ideal | Santa Fe, Argentina (hybrid or on-site); fully remote at Argentine companies | Prioritize; surface first |
| Acceptable | Fully remote at Spanish-speaking LATAM/Spain companies hiring from Argentina | Include normally |
| Borderline | None defined (edit this row to add one) | Include with a commute/relocation note |
| Too far | On-site or hybrid outside Santa Fe; any role requiring relocation | Exclude unless remote |
