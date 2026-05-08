# Open questions

Things that look wrong, are unresolved, or were deferred — with the
reason captured so future-you can re-evaluate.

This is the parking lot. Items here mature into:

- Roadmap entries (when the answer is "yes, do it") → `roadmap.md`
- ADRs (when the answer is "yes, with these tradeoffs") → `decisions/`
- Closed entries (when the answer is "no, here's why") — keep in this
  file under "Resolved" with date

---

## Active

*Format:*

```
### YYYY-MM-DD — short title
**Surfaced by:** <session / context>
**Question:** <what's actually being asked>
**Why it matters:** <consequence of leaving it open>
**Blocking:** <what can't proceed until this is decided, if anything>
**Status:** open
```

### 2026-05-08 — web `production` branch divergence vs `main`/`AR03-27-26`
**Surfaced by:** Branch audit during claude-kit install on web.
**Question:** `origin/production` (last touched 2025-12-19) has 2 unique merge commits (`4ae23a7`, `ef0a7dd`) carrying real file content not in `AR03-27-26` — including removal of ~12 frontend files (`AgentViewer.tsx`, `CredentialManager.tsx`, `Products.tsx`, `Support.tsx`, `PortalLoginAgent.tsx`, `SipChat.tsx`, `useSipWebSocket.ts`, `health.html/js`, `incidents.json`, `nginx.conf`) and addition of `frontend/.env`, `frontend/.env.production`, `r3api.py`. The two branches encode different intents: production = "trim to what we ship", AR03-27-26 = "kitchen sink + new features". `main` was just fast-forwarded to AR03-27-26 (Path 2 from the audit). The production cleanup direction is now diverged from main.
**Why it matters:** If production's file removals were correct (i.e., that work was deliberately retired), main/AR03-27-26 is carrying dead code Andrew may have re-introduced unintentionally in Jan/Feb 2026 (e.g., `agent viewer` work). If AR03-27-26 is correct (the work returned for real reasons), production needs to catch up. Without resolving this, web has two competing source-of-truth branches.
**Blocking:** No immediate work. Affects future cleanup PR scope and whoever owns the production deploy line.
**Status:** open — needs Andrew's input

### 2026-05-08 — web `chazz-4-1-26` orphan commit
**Surfaced by:** Branch audit during claude-kit install on web.
**Question:** Commit `efd4596` (Chazz, 2026-04-01, "chat work") is on a side-branch off `b4494c5` (2025-10-27 webbrowser-2 merge ancestor) and is not in `main`, `AR03-27-26`, or `production`. It touches chat WebSocket hooks, `chatApi.ts`, `fileApi.ts`, env files, `package-lock.json`, etc. Original assumption (Chazz branched off recent production) was wrong — the merge-base shows it actually branched off the October state, missing all of Andrew's Dec/Jan/Feb/Mar work.
**Why it matters:** Either the work was already redone elsewhere on AR03-27-26 (in which case the commit can be abandoned) or it represents unique chat-work that's now stranded. The diff vs AR03-27-26 is huge (10K+ lines) because the branches diverged for 6 months — manual review needed to extract semantic intent.
**Blocking:** Nothing immediate. Decision needed before formally closing chazz-4-1-26 branch.
**Status:** open

### 2026-05-08 — web `.DS_Store` is tracked + repo lacks entries for `.DS_Store` and `.ai/`
**Surfaced by:** Branch audit during claude-kit install on web.
**Question:** `.DS_Store` is currently committed in the web repo and `.gitignore` doesn't exclude it. `.ai/` (some other AI tool's working dir) is also not gitignored. Both pollute every commit's working tree.
**Why it matters:** Routine hygiene. Each macOS dev who touches the repo creates spurious diffs; CI gets noise. Cheap to fix.
**Blocking:** Nothing.
**Status:** open — can be addressed in a follow-up cleanup PR after the kit-install PR merges.

### 2026-05-08 — web platform declaration: `web` or `web + python`?
**Surfaced by:** claude-kit install on web — the kit's CLAUDE.md asks for a platform declaration.
**Question:** The web repo has root-level Python files (`wb-api.py`, `r3api.py`) and a `tokenserver/` subdir alongside the `frontend/` Vite/React app. Their roles aren't clear from the file structure alone. Until the role is clarified, the kit's `CLAUDE.md` declares `Platform: web`.
**Why it matters:** Determines which kit `<platform>-*.md` files agents read. If the Python files are real backends still in active use, declaring `web + python` makes more skills relevant.
**Blocking:** Nothing. Default `web` declaration is fine until the role is confirmed.
**Status:** open

### 2026-05-08 — ios `origin/AR1` orphan branch
**Surfaced by:** Branch audit during ios kit-install.
**Question:** `origin/AR1` has 1 unmerged commit (`a62e6d0` 2026-04-20 "OR structure") that's not in main. Older than the streaming work that was just merged. No local branch tracks it.
**Why it matters:** Either it's stale work that should be abandoned, or it's an in-flight thing that needs to land. Decision deferred so iOS kit install could proceed.
**Blocking:** Nothing immediate.
**Status:** open

### 2026-05-08 — three GitHub orgs across the rAI stack
**Surfaced by:** Sub-repo registration + push during web kit-install.
**Question:** rAI's repos span three GitHub orgs:
- `rAI-Software`: `rai-api`, `rai-mobile-ios`, `realtimefrontend` (web — moved here from `romeoai2024` mid-flight today, GitHub flagged the redirect)
- `romeoai2024`: `dockerizer` (devops)
- `ChazzCoin`: `rai-orchestration` (this orchestrator)

Should `dockerizer` move to `rAI-Software` for consistency, or is the split deliberate (e.g., personal vs. company ownership)?
**Why it matters:** Affects access management, webhook setup, gh CLI defaults, future automation. Cosmetic but compounds over time.
**Blocking:** Nothing.
**Status:** open

---

## Resolved

*Closed-out questions, with the resolution. Don't delete — history is
the point.*

_(populate as items are decided)_
