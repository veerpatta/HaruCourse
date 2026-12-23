## Readiness work toward the 90/100 gate — 5 October 2026

The creator asked for the readiness score to reach 90/100. All 224 lessons were independently reviewed (291 findings fixed, critical and major fixes re-verified); axe and keyboard audits pass; a pilot observation sheet and a device/screen-reader script exist; the multi-learner creator view, pilot-account provisioning and pilot records report are held on the `pilot-workspaces` branch pending the creator's approval (the creator excluded them from the minimal-UI release as unapproved access expansion — do not merge or deploy them without explicit approval); CI runs every check on push. The honest score is recorded in [the improvement-plan verification](docs/VERIFICATION-IMPROVEMENT-PLAN.md). The remaining points need a real learner pilot ([script](docs/PILOT-TEST-SCRIPT.md)), a real review cycle, a human content reviewer and [device and screen-reader tests](docs/DEVICE-AT-TEST-SCRIPT.md). Never simulate learners, reviewers or devices to raise the score; AI review is not a human reviewer's sign-off. Never read Haru's records for pilot reporting.

## Approved improvement-plan implementation and release — 4–5 October 2026

The creator explicitly authorized implementing the *Haru Course Improvement Plan* (4 October 2026) completely, committing and pushing to `main`, applying migrations and deploying to the live Cloudflare site. This supersedes the plan's own "bounded first batch" advice for this release only. Follow [the improvement-plan contract](docs/COURSE-AUTHORING.md#improvement-plan-contract--4-october-2026): recommended core path and technical extension (`src/corePath.ts`), three-session lessons with pause points, a transfer task on every lesson, balanced formative questions with `was` aliases and stable display order, route-complete rehearsals, `sensitive` participant fields with the device upload hold, the review loop with four separate progress states, and migration 0004. Corrections are in [the register](docs/CONTENT-CORRECTIONS-REGISTER.md); evidence and the honest readiness score are in [the improvement-plan verification](docs/VERIFICATION-IMPROVEMENT-PLAN.md). Implementation complete does not mean learner-validated: run [the pilot script](docs/PILOT-TEST-SCRIPT.md), an independent content review and physical-device/assistive-technology tests before claiming 90/100. Never let AI critique, time or self-review record reviewed or demonstrated states.

## Approved mobile PWA optimization and release — 13 September 2026

The creator explicitly authorized a deep mobile PWA optimization, committing and pushing the complete change set to `main`, deploying it to the live Cloudflare site and testing automatic save, backend persistence and progress with the isolated `test` identity. Preserve the existing course, IDs, records and learning semantics while making navigation, progress, lesson entry, action controls, installed-app safe areas, offline reopening and update delivery clear on phones. Record evidence in [the mobile PWA verification](docs/VERIFICATION-MOBILE-PWA.md). Native-device observation and assistive-technology testing remain separate from emulated browser QA.

## Approved all-course beginner implementation and release — 13 September 2026

The creator explicitly authorized completing the beginner-comprehension work for Modules 11–20, committing and pushing the whole change set to `main`, deploying it to the live Cloudflare site and smoke-testing saves, backend persistence and progress with the isolated `test` identity. This supersedes the planning-only and wait-before-expansion limits for this implementation. All 224 teaching lessons must retain their published IDs, 2,866 worksheet field IDs, record version 1, existing learner work and full required practice. The independent diagnostic remains uncoached. Record local and hosted evidence in [the all-course beginner verification](docs/VERIFICATION-BEGINNER-ALL-LESSONS.md); learner observation and formal assessment remain separate.

## Beginner comprehension and optional AI learning plan — 13 September 2026

The creator reports that the detailed course still feels confusing to a beginner and requests a researched brainstorm and plan for every lesson, with plain explanations, exact what/where/how guidance, optional copy/paste AI learning activities, and understandable timer/progress presentation. This request is **Markdown planning only**; it does not authorize implementation or a new release. Read [the beginner experience plan](docs/BEGINNER-EXPERIENCE-PLAN.md), [research](docs/BEGINNER-RESEARCH.md), [AI activity guide](docs/AI-LEARNING-ACTIVITIES.md) and [224-lesson improvement map](docs/BEGINNER-LESSON-PLAN.md) after the authorities below.

Future teaching should explain a familiar situation and demonstrate the thinking before asking for independent work. Keep essential plain-language explanation and examples visible beside the answer; the earlier terse-bullets-only rule must not hide needed teaching. Preserve all required work, IDs, records, Learn → Do → Check → Your work and the established visual style. AI is optional, bounded, text-only, paired with a complete local alternative and a learner-owned return task. It cannot guarantee current facts or replace research/independent work. The diagnostic remains uncoached. Keep automatic active-course time, manually added external time and explicit practice completion distinct. The new plan is not learner validation; pilot and observation gates remain open.

## Approved all-course action expansion — 13 September 2026

The creator explicitly approved continuing the saved-action pattern from Module 6 through Module 20. All 224 published teaching lessons now use the saved Learn → Do → Check → Your work action reader while retaining the authored teaching, routes, demonstrations, checks and all 2,866 worksheet field IDs. The later-module plans are derived from each lesson's own recommended/alternative route and its check instructions; every Check links back to the worksheet step it names. Publication, learner observation and formal assessment remain separate and must be reported honestly. Follow the current contract and [all-course action verification](docs/VERIFICATION-ALL-ACTIONS.md).

## Previous approved expansion — Modules 1–5, 12 September 2026

The creator explicitly approved extending the Lesson 1 action pattern across the first five modules and publishing it. This superseded the earlier wait-before-expansion instruction for these modules. All 43 lessons received saved action flows, lesson-specific starting routes and linked answer repairs; all 616 worksheet field IDs were preserved. Learner observation and formal assessment remained separate and unclaimed. Historical evidence stays in [Modules 1–5 verification](docs/VERIFICATION-MODULE-ACTIONS.md).

## Previous Lesson 1 release — small actions and honest progress, 12 September 2026

The current release refines only Module 1 Lesson 1 (week1-day1-v1) into one small action at a time, preserving all 36 worksheet fields and the full workload. All 224 teaching lessons are published; the remaining 223 have not been reviewed against this new action-by-action standard. Shared tracking improvements do not establish teaching refinement or learner validation.

Follow [the action and tracking contract](docs/COURSE-AUTHORING.md#small-action-and-tracking-contract--12-september-2026). Required work, practice finished, recorded time, creator feedback and mastery are distinct. Automatic time counts focused course activity and pauses outside the course or after five minutes without interaction. External study time is added manually. Time and navigation never finish practice.

Keep Learn → Do → Check → Your work and the existing cream/green/serif style. Show the exact action, destination and sufficient output beside its answer control; keep essential teaching visible. Present supported examples before independent work, collect a reason before feedback, and let the learner repair the relevant saved answer beside it. Save the exact action and formative Check responses for return; no score is calculated.

Preserve IDs, record version 1, storage keys, old answers and feedback revisions. Observe Haru completing and resuming Lesson 1 without coaching before redesigning another lesson. Her observed use is still pending. The original vision stays immutable. Dated historical sections below describe earlier states and do not override this current standard.

## Beginner teaching implementation — 7 September 2026

`week1-day1-v1` is revised against the audit and is the reference for the pattern; see the beginner teaching contract in docs/COURSE-AUTHORING.md for the `demo`, `supported`, `reveal`, `checks` and `saveRoute` members and the rules the content checker enforces. Update delivery is fixed (the worker answers `SKIP_WAITING`; the notice carries an Update now button that waits for unsaved drafts), but the live update swap still needs one confirmation in a real browser. Do not refine the next lesson before Haru has been observed using Day 1 without coaching; record what she does, not what she should do.

## Guided practice implementation — 7 September 2026

The shared guided-practice UI (`src/PracticeGuide.tsx`) and Module 1 worksheets are implemented. The all-course audit has reopened their beginner teaching review: worksheet-enabled does not mean teaching-refined or learner-validated. Follow the current audit and ledger, starting again with `week1-day1-v1`. Worksheet field ids are record keys and must never be renamed. Verify a video's playback or publisher subtitle track before assigning it; never invent timestamps.

## Latest agreed plan — 7 September 2026

Read [docs/LEARNING-EXPERIENCE-PLAN.md](docs/LEARNING-EXPERIENCE-PLAN.md) after the authorities listed below. Implement the agreed guided practice, in-app worksheets, contextual help, optional verified video-action pairs and clearer work/resume flow one lesson at a time. Start with shared UI and `week1-day1-v1`; preserve the independent baseline. Keep browser-side exercises, bounded cloud saves and external video/file links within existing free allowances. Uploads, paid services and formal scored assessment are separate deferred work. Track refinement separately from publication and learner progress. All 224 teaching lessons are already published; refine them rather than treating later modules as unauthored.

## Practical apprenticeship refinement — 6 September 2026

Use the activity authority in src/apprenticeship.ts and journey authority in src/journey.ts alongside the existing teaching. Every published lesson needs concrete workspace setup, a starter, hints, save instructions and an artifact handoff; the diagnostic gets no coaching or AI. AI rehearsals are optional, text-only and paired with a non-AI route. Keep future modules planned until authored. Generate workspace and portfolio documents with the lesson documents; see docs/COURSE-AUTHORING.md.

## Latest design instruction — 6 September 2026

Keep the established cream/green/serif style. Use concise teaching and a guided Learn → Do → Check → Your work reader for existing and future lessons. Show exact actions and expected outputs; put deeper explanation in optional details. Main navigation is Learn, Course map and My work; Account holds utilities. Follow docs/COURSE-AUTHORING.md for the shared content model and generated baseline/lesson documents. Preserve original vision, IDs, records and bookmarks.

<!-- BEGIN:dev-workflow -->
# Default development workflow (owner, 23 December 2026)

The owner's default for all his software is **Discover → Build → Prove → Release and improve**. The full
method lives in one place, his Notion page [AI Software Development Workflow](https://app.notion.com/p/43db9c8fd93181e9ae32dc5a7791b6fe)
(private). Read it when you can reach it; if you can't, say so in one line and follow this summary.
Where the two differ, the rules in this repository win.

- **Discover.** Find the real problem before the asked-for solution, and say so when there is a better one. For a
  meaningful feature compare a simple, a balanced and an ambitious option, recommend one, and write down what
  success and failure look like. Don't widen the approved scope silently.
- **Build.** Reproduce a bug before fixing its root cause. Make the smallest complete change, with its tests and its
  loading, empty, error and recovery states. Decide routine, reversible things yourself.
- **Prove.** Have a reviewer with fresh context check a meaningful change against the original request and the actual
  diff, then fix and recheck. Record each check as passed, failed, blocked or not run. Never call an unrun check
  passed, and say so when no independent review was possible.
- **Release and improve.** Follow this repository's release rules. Check the live result only where that is allowed.
  Turn a repeated mistake into a test or a rule.
- **Scale it to the risk.** Cosmetic: light. Normal: all four steps. Major: more research, a prototype, a separate
  evaluation. Money, personal data, sign-in, permissions and database migrations: the strictest checks here, and the
  owner's authorisation where these rules ask for it.
- **Report** meaningful work briefly: what changed and why this way, improvements noticed, what was independently
  reviewed, checks that passed, what is unverified, ready to merge or not, ready to roll out or not, live status, and
  the next best improvement.

**In this repository:** "HaruCourse agent instructions" below holds the content contract and
the checks. The dated notes above say what is approved. A release still needs the creator's approval.
<!-- END:dev-workflow -->

# HaruCourse agent instructions

## Beginner teaching audit — 7 September 2026

Read `docs/BEGINNER-LESSON-AUDIT.md` before refining any lesson. It is the all-224-lesson gap register and the current implementation baseline. A refined lesson must teach through **See it → Try it with help → Try it yourself → Check the reason → Improve your work → Save and continue**, while the interface keeps Learn → Do → Check → Your work. Do not count a worksheet or shared component as completed teaching. Preserve shipped worksheet field IDs. Keep the learner's required work small enough to understand, reveal repeated rows progressively, make checks collect a reason before feedback, and make save/review instructions match the chosen route.

Do not assume access to participants, a team, an engineer, a working prototype or prior artifact. Provide an honest practice route that preserves the competency and labels supplied or simulated material. Tool lessons need a known starting screen or downloadable starter, exact controls, expected visible result and recovery from a common failure. Fix and validate lessons one at a time; update the audit row, refinement ledger and PROGRESS.md with actual evidence. Haru's observed use remains separate from agent or creator QA.

Before authoring or changing behavior, read in order:
1. COURSE-VISION-ORIGINAL.md (preserved source; never rewrite it).
2. COURSE-REQUIREMENTS.md, especially the latest agreed refinements and 17-area matrix.
3. COURSE-BLUEPRINT.md and src/modules.ts (complete sequence and prerequisites).
4. RESOURCE-LIBRARY.md (approved IDs, free restrictions, verification scope and open research).
5. PROJECT-PLAN.md, PROGRESS.md, docs/BEGINNER-LESSON-AUDIT.md and docs/COURSE-AUTHORING.md.

Explicit user refinements override earlier scheduling text. Use Levels → Modules → Lessons, no deadlines; two hours is optional session guidance. Preserve all published lesson IDs, record versions, local-storage keys and feedback associations. Never infer mastery from reading, time or readiness. Creator browsing must not change learner progress or bookmark.

Follow the full lesson contract and authority table in docs/COURSE-AUTHORING.md. Do not expand lessons outside the mapped sequence or claim planned modules are published. Verify changing links and cost restrictions at authoring/release. Public documentation access is not proof that a free tool workflow was tested. No required trials, cards, paid features, paid AI or pirated books. Use the approved free alternative when an optional tool is unavailable. Never fabricate participants, research or impact.

Run npm.cmd run docs:generate after content edits, npm.cmd run test:content, npm.cmd run build, and meaningful persistence tests for backend changes. Test offline, reload, conflicts and account isolation whenever synchronization changes. Use the test account for hosted write QA; preserve Haru's records. Secrets stay in ignored files/Cloudflare bindings, never tracked docs or logs. Report actual checks, unresolved gaps and release state honestly. Do not call the complete course authored or formal assessment implemented until that is true.

<!-- BEGIN:browserstack -->
## Cross-browser and real-device testing (BrowserStack)

BrowserStack (Janmejay's GitHub Student Pack licence) is available for this project. Use it after UI, CSS, layout, PWA or mobile changes to check the real browsers and phones that local Chromium can't show - Safari on iPhone, Chrome on Android, Edge and Firefox on Windows.

- **Coding agents (Claude Code, Codex, Cursor):** `.mcp.json` registers BrowserStack's official remote MCP server as `browserstack` (one-time `/mcp` sign-in). Codex: `codex mcp add browserstack --url https://mcp.browserstack.com/mcp`, then `codex mcp login browserstack`.
- **Agents that drive Chrome (Cowork / Claude in Chrome):** Janmejay's Chrome has the BrowserStack extension installed and is signed in - use https://live.browserstack.com/dashboard.
- How-to, default device set, localhost testing and troubleshooting: [docs/BROWSERSTACK.md](docs/BROWSERSTACK.md).
- Never a blocker: if BrowserStack isn't available (no sign-in, plan limit, network), say so in your summary and carry on.
<!-- END:browserstack -->
