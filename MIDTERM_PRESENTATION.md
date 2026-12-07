# Midterm Presentation — Content Outline
**BarmeniaGothaer Team · Agentic Testing Factory**
Dec 8, 2026 · 14:00–14:40 slot (BarmeniaGothaer teams) · 10 min per team (talk + Q&A) · Partners: Maren Quambusch, Sascha Arndt

Required coverage (per organizer email): (1) understanding of the use case, (2) proposed approach/solution, (3) planned next steps, (4) open questions for the industry partners. **No results expected at this stage.**

Target: ~6–7 min talking (8 slides), leaving ~3 min for partner feedback/Q&A.

---

## Slide 1 — Title
- Team name (placeholder — fill in)
- "Agentic Testing Factory — Midterm Update"
- Names, date, course (GenAI/Agentic AI Challenge, Uni Köln), partner: BarmeniaGothaer

**Speaker notes:** 10 seconds. Just orient the room.

---

## Slide 2 — Our understanding of the use case
- BarmeniaGothaer needs to test systems that consume **business documents** (specs, forms, claims, contracts).
- Barmenia's brief: given business requirements, **auto-generate business test cases/scenarios at scale**.
- Generated artifacts should look like **real-world documents**, not clean synthetic ones.
- Restated in our own words: *"Turn a requirements document into a diverse, labeled corpus of test documents — across formats and realism levels — that downstream systems can be tested against."*

**Speaker notes:** Show we actually read and internalized the brief, not just paraphrased it. This is the slide where you prove problem understanding.

---

## Slide 3 — Scope we're focusing on for the MVP
- **Input:** one or more requirement documents (what fields/rules a document of a given type must satisfy).
- **Step 1 — Rule derivation:** per file type, derive the rule set a valid document must follow (required fields, formats, constraints).
- **Step 2 — Document generation:** generate documents per requirement, **deliberately varying which requirement is violated or missing** per generated file — this is what makes the corpus useful for testing, not just demo data.
- **Step 3 — Realism / degradation:** apply a distortion step (blur, skew, noise, scan-like artifacts, handwritten-style rendering) so the corpus matches what Barmenia actually receives in practice, not idealized PDFs.
- **File types in scope first:** digital documents (PDF, Word/text) **and** scanned/handwritten-style documents — we're including the harder, degraded-document case early since it's central to the brief, not an afterthought.

**Speaker notes:** This slide shows you scoped deliberately, and that your scope boundary matches what Barmenia themselves defined as MVP — reassures them you're not scope-creeping or missing the point.

---

## Slide 4 — Proposed approach: start simple, then go agentic
- We're deliberately building this in **two stages**, as a baseline-then-agent roadmap (mirrors this course's own "when do you actually need an agent?" guidance):
  1. **Baseline (one-shot):** give the model an input document and a prompt — "create files like this" — then apply the distortion script to the output. That's it: no rule extraction step, no orchestration, no multi-step planning. Purely there to get an end-to-end pipeline running fast and to have a reference point.
  2. **Agentic pipeline (later milestone):** follows the architecture BarmeniaGothaer themselves sketched in their use-case deck — **Context Agent**, **Test Case Documentation Agent**, **Test Asset Agent**, **Asset Quality Agent**, coordinated by an **Orchestrator** (workflow & context management, state tracking, quality controls, retry mechanisms, governance & compliance, audit & traceability).
     - *Note for us:* their official one-page brief explicitly says "no predefined architecture — students are encouraged to define their own approach." The 4-agent/orchestrator design is from their own illustrative slide deck, not a mandatory spec — we're choosing to align with it because it's a credible, partner-validated starting point, not because we're told to.
- **Why start with the baseline:** it gives us a working end-to-end pipeline fast, and — critically — a reference point to measure whether the added complexity of agents actually buys us better coverage, diversity, or realism later. We don't want to justify agentic complexity on faith.
- **Open design question we haven't settled:** should the *input* to the system be free-form requirements (chatbot-style, user describes what's needed) or example/reference documents the system should imitate — or both? Barmenia's own input list names both requirement-type docs *and* existing test assets/documentation as valid inputs, so this is genuinely open, not just on our side. Listed as an open question for the partners.

**Speaker notes:** This is the one architecture slide — don't over-invest time here, it's one slide among several per your own framing. State it, don't defend every box.

---

## Slide 5 — Architecture sketch (diagram slide)
*(diagram only: Stage 1 — document → prompt → distortion → test document; Stage 2 below it — Business docs + test data → [Context Agent, Test Case Documentation Agent, Test Asset Agent, Asset Quality Agent] under an Orchestrator bar → test cases & test assets. See LaTeX/TikZ for the rendered version.)*

**Speaker notes:** Let the picture do the talking — 15–20 seconds, point at the two rows, say "today we have stage 1 designed, stage 2 is the target architecture, following BarmeniaGothaer's own proposed design."

---

## Slide 6 — Planned next steps (until end of project)
- Finalize the requirement → rule schema (what a "rule" looks like per file type).
- Build and run the single-prompt baseline end-to-end on a first file type.
- Build the distortion/degradation module (blur, skew, noise, handwritten-style rendering) as a standalone, reusable script.
- Define evaluation criteria to compare baseline vs. agentic pipeline later: requirement coverage, document realism, diversity of generated edge cases, generation cost/latency.
- Only once the baseline is validated: decompose into the multi-agent pipeline and re-run the same evaluation.

**Speaker notes:** Keep this crisp — bullets, not prose. This is literally what they're grading you on at this checkpoint ("planned next steps").

---

## Slide 7 — Open questions for BarmeniaGothaer
1. **Input format:** should the system take **free-form requirements** (chatbot-style — a user describes what's needed) or **example/reference documents** it should imitate — or support both? We haven't settled this and it shapes both the baseline and the agentic pipeline.
2. Could we get **sanitized/representative sample requirement and/or reference documents** so our generated test documents match your real structure and vocabulary, not a guess?
3. What does **"realistic"** mean concretely for your use case — which distortion types and severities (scan quality, handwriting legibility, missing-field patterns) actually show up in your production documents?
4. Do you already have a **test-case schema or template** (expected output format) we should align our generated artifacts to, or are we free to propose one?
5. How important is **traceability** (linking each generated test document back to the specific requirement/rule it was designed to test) at this MVP stage — nice-to-have or required from day one?

**Speaker notes:** This slide is explicitly requested by the organizers — don't skip it, and don't make up throwaway questions. These five are genuinely load-bearing for scoping your next 6 weeks correctly.

---

## Slide 8 — Thank you / Discussion
- Thank the partners, invite questions.
- Optionally repeat the single most important open question if time is short.

**Speaker notes:** With a 10-minute hard cap including Q&A, assume you'll only get through ~6 minutes of talking before partners start responding — that's fine, it's by design.

---

## Timing budget (6–7 min talk)
| Slide | Time |
|---|---|
| 1 Title | 0:10 |
| 2 Use case understanding | 1:00 |
| 3 MVP scope | 1:30 |
| 4 Approach (baseline→agent) | 1:15 |
| 5 Architecture diagram | 0:20 |
| 6 Next steps | 0:45 |
| 7 Open questions | 1:00 |
| 8 Thanks | 0:10 |
| **Total** | **~6:10** |

Leaves ~3:50 of the 10-minute slot for partner feedback and discussion.
