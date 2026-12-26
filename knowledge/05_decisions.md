# 05: Decision log
Last verified: 2026-11-24 · Weights and scores are **Assumption** (set by Claude, to be confirmed by the user)

## D1. Motion strategy. Status: Proposed
Question: how much scroll-driven motion should the site use?
Criteria (weight): Clarity for time-poor, task-oriented evaluators (35%) · Memorability / "impress" (25%) ·
Accessibility and performance (20%) · Build and maintenance cost (20%)

| Option | Clarity | Impress | A11y/Perf | Cost | Weighted |
|---|---|---|---|---|---|
| A. Static, polished (no scroll effects) | 9 | 4 | 10 | 9 | 0.35·9+0.25·4+0.2·10+0.2·9 = **7.95** |
| B. Calm core + 1–2 signature scroll moments | 8 | 8 | 8 | 7 | 2.8+2.0+1.6+1.4 = **7.80** |
| C. Full cinematic scrollytelling (every section scroll-driven) | 4 | 9 | 4 | 3 | 1.4+2.25+0.8+0.6 = **5.05** |

- Sensitivity: A and B are within 0.15. If Impress weighs 30% and Clarity 30%, B wins (7.8 vs 7.7). C loses under any plausible weights.
- Recommendation: **B**, because the user's goal explicitly includes "impress". It stays close to A on clarity only if the rules hold:
  hero text is static and readable at once; pinned sections stay short and below the fold; key content (case-study summaries,
  contact) never sits inside a scrolljack; sticky nav; full `prefers-reduced-motion` fallback [S13, S14, S15].
- Reversible: yes (the engine is layered on a static skeleton). Confidence: Med.
- What would change it: a usability test where 2 of 3 non-designer testers fail to find "how to work with me" within 30 s → drop to A.
- Kill criterion: mobile LCP > 4 s or CLS > 0.25 after optimisation → remove the heaviest scroll moment [S9].

## D2. Information architecture. Status: Proposed
Options: (a) one long page only · (b) one landing page with two audience paths + a detail page per case study · (c) classic multi-page site.
Recommendation: **(b)**. The landing page answers the 10 s test and routes "Hiring" vs "Collaborating". Detail pages hold the
problem → role → process → result story [S1, S2], and each section and page has a stable URL to send [S10].
Confidence: Med.

## D3. Visual assets. Status: Proposed
Options: (a) the user's real artifacts (screenshots, charts, reports, photos) + code-drawn visuals (SVG/CSS/canvas) · (b) AI-generated
photoreal imagery via kie.ai (costs credits; uploads reference images to a third-party host).
Recommendation: **(a)**. Real artifacts are assessment signals [S8], cost nothing and send no data out.
Generated imagery can never stand in for real work and could mislead if it looks like the user's real output.
Revisit (b) only for a purely decorative hero plate, with explicit approval and a credit estimate first. Confidence: High.

## D4. Hosting. Status: Proposed (low stakes)
GitHub Pages from this repo (free, static, versioned). Alternatives: Vercel/Netlify. Decide at deploy time.

## Sitemap proposed under D2 (for review)
1. Hero: name, one-line positioning ("I build X for Y"), 2 CTAs (See work · Work with me), 1 proof line (headline metric/logo/result)
2. Proof strip: 3–4 verifiable facts, each linked to evidence
3. Selected work: 3–5 case studies (card → detail page: problem, role, process, result, constraints, artifacts)
4. Now: current projects with status and what help/partners are wanted
5. Work with me: engagement modes (hire full-time · project/contract · research collaboration · advisory), the kinds of projects you
   take, how a collaboration runs (steps), what you need from the partner
6. About: short story, principles, CV download (PDF) for recruiters
7. Contact: e-mail + calendar link + LinkedIn/GitHub. No form that collects more than needed.

## D5. Privacy. Status: Proposed (applied as a precaution)
This repository is public. Raw CV files, notes and story drafts live in `private/` (git-ignored) and are never committed.
Only copy the user has approved for publication goes into the site. Course materials and licensed raw market data are never published.

## D6. Adding, replacing and removing projects. Status: Requested by the user (2026-12-25); mechanism Proposed
Requirement: projects will be added, replaced and removed over time, so this must be easy.
- One content file per project: title, question, result, role, methods, stage (Research / Test / Explain), status, priority, links, observation count.
- A small build step generates static HTML from those files: Home cards (top four by priority), the detail page, the "All work" page and the observation count.
- To remove a project, set its status to `archived`. The card disappears and its URL keeps working.
- This repo is public, so unfinished drafts stay in `private/` (git-ignored) until they are ready to publish.

## D7. Visual direction. Status: Decided by the user (2026-12-25): option A, lacquer red ground
Weights as in D1. Scores are **Assumption** (set by Claude).

| Option | Clarity | Impress | A11y/Perf | Cost | Weighted |
|---|---|---|---|---|---|
| A. Lacquer editorial: long-read pages, one signature scroll moment | 9 | 8 | 9 | 7 | **8.35** |
| B. Gallery of project objects | 7 | 7 | 7 | 8 | **7.20** |
| C. Full cinematic scroll film | 5 | 9 | 5 | 4 | **5.80** |

- Recommendation: **A**. Signature move: every real observation behind the work is one eggshell fragment. Fragments scatter, group by study, then form one line.
- Sensitivity: A stays first for any "Impress" weight from 10% to 60%.
- Charts never use red, because red means a falling price on Vietnamese stock boards.
- Structure confirmed the same day: one Home page plus sub-pages, with empty frames until real photos arrive.
- The peak was extended: the line of shards goes on to tile the word "evidence". Awaiting the user's review.
- The first build stays in `private/` until the user approves publishing.

## D8. Evidence, story and how much to open. Status: Requested by the user (2026-12-26); mechanism Proposed
- Survey sizes are not used as headline numbers. The surveys were answered once, with no follow-up, and the site says so.
- This changes D7: shards no longer stand for a count. They refer to the eggshell technique of Vietnamese lacquer (small pieces, one picture).
- About is one chain. Each part ends with the limit that led to the next part.
- Publications show the full official title, the venue and the publisher.
- Interviewees and partner companies are never named. The site describes how the work was done.
- Three levels of access per project (Proposed): open in full (published work), summary with the rest on request (team, company or personal analysis), not shown.
- Projects still to be made appear as empty boxes on the private copy only. Nothing is invented to fill them.

## D9. Finance evidence. Status: Requested by the user (2026-12-26)
- Two finance projects (a team company valuation and a stock-return forecast) are taken off the site for now, because the user is less confident defending them.
- One solo project replaces them: forecasting beta for Ho Chi Minh Stock Exchange companies with a Bayesian model. It stays a draft until the user has checked the wording.
- The page says where the model fails and that an AI assistant wrote most of the code.
- The website, LinkedIn and the resume use the same claims and the same dates.
