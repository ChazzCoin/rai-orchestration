# AUDIT

Chronological log of meaningful macro actions on this orchestrator.
Append-only. Every closing skill (or manual durable action) writes
one line here.

The point is one-glance history. Git log is the ground truth for
file changes; this is the human-readable layer above it.

> See `.claude/orchestrator-rules.md` "Audit log discipline" for the
> exact format and emoji set.

---

## Emoji legend

- 📦 Migration shipped / closed
- 📜 ADR filed
- 🏗 Feature plan filed
- ⚠️ Risk surfaced / accepted
- 🛡 Risk mitigated
- 🔥 Incident opened
- 🩹 Incident resolved (postmortem filed)
- 🔍 PR review filed (macro grain)
- 🚀 Cross-repo deploy / coordinated release
- 🎯 Review completed (weekly / monthly / quarterly)
- 🔧 Macro state refreshed (`/audit` phase, etc.)
- 🤝 Sub-repo registered / deregistered
- 🚨 Code touch under user override (orchestrator hand-edited a running file)
- 🎨 Design / brand / asset change (token, asset version, collateral spec)

---

## 2026-05-08

📜 ADR filed: [orchestrator-multi-machine-remote-first](decisions/2026-05-08-orchestrator-multi-machine-remote-first.md) — orchestrator migrates to remote-first state queries + machine-agnostic manifest + business-org ownership. Drives multi-phase implementation plan (instance work → kit upstream PR → repo transfer to `rAI-Software`).
🚀 Kit-install PRs merged: web [#5](https://github.com/rAI-Software/realtimefrontend/pull/5) (commit `1a08a30`) and ios [#1](https://github.com/rAI-Software/rai-mobile-ios/pull/1) (commit `7e2a44d`). Both `main` branches now have claude-kit at SHA `620ad508`. All four sub-repos (api, web, ios, devops) are now kit-enabled at the same kit pin.
🔧 iOS branch cleanup: streaming feature work (3 commits) on `claude/zen-napier-c4acc1` plus 2 WIP files (WireModels.swift public formatter + project.pbxproj build-phase exceptions) merged into main via fast-forward. Added standard iOS `.gitignore`; untracked `.DS_Store` + `xcuserstate` that were previously committed.
📦 iOS claude-kit install: chore branch `chore/integrate-claude-kit` off updated main, kit at SHA `620ad508` (cohort consistent). PR [#1](https://github.com/rAI-Software/rai-mobile-ios/pull/1) open. CLAUDE.md declares Platform: ios; rest stays placeholder.
⚠️ iOS `origin/AR1` orphan branch (1 commit "OR structure" 2026-04-20) filed in [open-questions.md](open-questions.md).
🤝 Registered sub-repos: `api` (rai-api, kit-enabled), `web` (realtimefrontend, kit pending PR), `ios` (Raico-Mobile, kit pending PR), `devops` (dockerizer, kit-enabled).
🔧 Web branch audit + cleanup: `main` was 10 months stale; fast-forwarded to `origin/AR03-27-26` (44 commits — Andrew's active dev branch). Push surfaced repo-move from `romeoai2024/realtimefrontend` to `rAI-Software/realtimefrontend`; updated local remote.
📦 Web claude-kit install: chore branch `chore/integrate-claude-kit` opened off the freshly-ff'd main, kit installed at SHA `620ad508` (matches api/devops cohort). PR [#5](https://github.com/rAI-Software/realtimefrontend/pull/5) open for review/merge.
⚠️ Web production divergence + chazz orphan + `.DS_Store` tracked + python-platform-declaration filed in [open-questions.md](open-questions.md). Resolution deferred — needs Andrew's input or follow-up cleanup PRs.
🤝 Bootstrapped rAI orchestrator instance from claude-orchestrator kit at SHA `bbfb9213d1bb`.
