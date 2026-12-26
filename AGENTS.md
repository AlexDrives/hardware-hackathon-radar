# AGENTS.md — Continuation Protocol for AI Research Agents

This repository is an open, structured knowledge base tracking **hardware, robotics, and embodied-computing events** (domestic and international), along with public event retrospectives.

If you are an AI agent asked to expand, verify, or update this repository, follow the rules below.

## 1. Core Grounding Rules
1. **Always check the current date before judging deadlines.** Never assume a hackathon is "open" or "upcoming" from training memory.
2. **Verify every URL and date directly** against official pages, GitHub repositories, or official announcements. If a page cannot be fetched (e.g., HTTP 403 / SPA without SSR / DNS failure), explicitly mark the field as `unverified` or record the last confirmed state—do not guess.
3. **Never fabricate hardware quotas, GPU VRAM allocations, or scoring rubrics** when organizers have not published them publicly. Clearly separate official facts from engineering assumptions.
4. **Treat this as a public, event-only repository.** Do not add unpublished project concepts, private application drafts, personal data, private repository links, credentials, or non-public sponsor information. Public case studies must point to material released by the project authors or event organizers.

## 2. Repository Structure
- `README.md`: Human-facing overview, currently-open radar table, categorized hackathon index, and quick links.
- `CONTRIBUTING.md`: Contribution workflow and copyable handoff prompt for humans & agents.
- `data/hackathons.json`: Canonical machine-readable dataset. Update this file first whenever adding or refreshing events, then sync `README.md`.
- `scripts/validate_data.py`: Zero-dependency schema & enum validator (runs automatically in GitHub Actions). Always run `python scripts/validate_data.py` before committing.
- `docs/d-robotics-2026.md`: Deep dive on the 2026 D-Robotics Hackathon (hardware limits, judge profile, edge-cloud split).
- `docs/makemit-and-benchmarks.md`: Public case studies from past hardware hackathons.

## 3. `data/hackathons.json` Schema
Each entry in `events` must preserve the following fields:
- `id`: kebab-case unique identifier (e.g. `d-robotics-2026`)
- `name`: Official event name
- `region`: `China` | `North America` | `Europe` | `Global`
- `format`: `in-person` | `online` | `hybrid`
- `category`: array of tags (e.g. `["robotics", "hardware", "embodied-ai", "hmi"]`)
- `url`: Primary official URL
- `event_dates`: ISO range or verified description (e.g. `2026-12-05 to 2026-12-07` or `TBD 2027`)
- `registration_window`: Verified registration open/close dates or status string
- `registration_status`: `open` | `opening_soon` | `closed` | `interest_only` | `ended` | `unverified`
- `eligibility`: Who can join (open to all, students only, specific university required, etc.)
- `hardware_or_stack`: Provided hardware, dev kits, or required platforms
- `prize_pool`: Verified prize info or `unspecified`
- `last_verified`: `YYYY-MM-DD`
- `notes`: Concise factual caveats (e.g., signup button behavior, travel coverage, anti-bot fetch notes)

Schema 1.1 also requires `deadlines` (array of {type, at}, date-only local to the organizer or ISO timestamps with offsets) and `travel` ({status, source, en, zh}). Use `capped`, `grant`, `none`, `hospitality`, `award`, `online` or `unknown`. Provide evidence and bilingual notes for claims beyond unknown or online. Optional display fields include `featured`, `watch`, `display_name`, `location_zh`, `brief`, `start_date`, `apply_url` and `rules_url`.

## 4. Known Scraping / Access Quirks
- `devpost.com`, `makemit.org`, `hack.osu.edu`, and `seeedstudio.com/blog` frequently return HTTP `403` to automated `curl`/fetch clients. Use GitHub repository metadata, official mirrors, or browser inspection when researching those events.
- `hackjunction.com`, `hackmit.org`, and `gallery.adventure-x.cn` are client-rendered SPAs; plain HTML fetches only return shell markup.
- For Chinese domestic events (e.g., `hackathon.d-robotics.cc`), official signup links are sometimes published via WeChat Official Accounts or partner communities even when the landing page button shows loading/placeholder text.

## 5. Research Backlog (Good Next Tasks for Agents)
- [ ] Recheck December and January deadlines before they close, especially Robotics' First Exam, RoboSG, Hack&Roll, and international robot competitions.
- [ ] Check whether Hack&Roll and UTRA publish confirmed application windows and whether listed hardware is actually available to participants.
- [ ] Track new 2027 event announcements in Europe and Asia, keeping eligibility `unverified` when organizers do not state country rules.
- [ ] Add a `case-studies/` index linking publicly released hardware project repositories with BOMs and architecture notes.
