# ADR — Orchestrator becomes multi-machine, remote-first, business-owned

**ID:** 2026-05-08-orchestrator-multi-machine-remote-first
**Status:** Accepted
**Date:** 2026-05-08
**Decider(s):** Chazz Romeo

## Context

The orchestrator was bootstrapped today (2026-05-08) under the kit's
"option 1" model: `state/manifest.md` records absolute local paths
(`/Users/chazzromeo/rAI/rai-api`), and skills do `git -C <path>` to
read sub-repo state. The kit's
[`.claude/sub-project-registration.md`](../.claude/sub-project-registration.md)
explicitly anticipates this becoming wrong when three conditions hit:
multi-machine, multi-person, or remote orchestrator. All three apply
now:

1. **Mobile.** Working on macro-architectural artifacts via Claude Code
   mobile is a stated goal. Mobile has no filesystem at the recorded
   paths.
2. **Multi-person.** Chazz's brother is joining as a collaborator on
   the orchestrator. His paths will differ from Chazz's.
3. **Business ownership.** The orchestrator instance moves from
   `ChazzCoin/rai-orchestration` to `rAI-Software/rai-orchestration` to
   become company infrastructure rather than personal tooling.

The current path-based model can't satisfy any of these without each
user maintaining a forked manifest — defeating the point of a shared
orchestrator.

## Decision

Migrate the orchestrator (and the upstream `claude-orchestrator` kit)
to a remote-first model. The committed manifest carries only canonical,
machine-agnostic data (`git_remote`, role, default branch, kit-enabled
status). Per-machine local paths move to a gitignored
`.claude/local-paths.json`. Skills query GitHub via `gh api` /
`git ls-remote` first; local working-tree access becomes an
optimization when `local-paths.json` is configured *and* the operation
genuinely needs working-tree state. A `bin/setup` script handles
first-clone bootstrap for new collaborators (path config or
remote-only mode).

## Alternatives considered

### Status quo — path-based, single-machine

Keep the current `local_path` in manifest. Each user maintains a
private fork or hand-edits the manifest after pulling. Rejected:
manifest churns on every cross-machine pull, brother's commits would
overwrite Chazz's paths and vice versa, mobile remains entirely
broken. Also: GitHub-shared orchestrator becomes a lie — it advertises
paths only meaningful to one specific laptop.

### Symlinks into the orchestrator dir (kit's "option 3")

Symlink each registered sub-repo into `<orchestrator>/repos/<name>`,
register relative paths. Rejected for the same reason the kit already
rejected it: adds a layer with no real benefit; per-machine setup is
still required (`ln -s` on each machine); doesn't solve mobile.

### Clone into orchestrator dir (kit's "option 2")

Orchestrator clones each sub-repo into its own subdirectory. Rejected:
duplicates active dev checkouts, "which clone is canonical" confusion,
fights with developers' existing IDE-open repos. Also doesn't fix
mobile — still need filesystem access to the orchestrator's clone dir,
and mobile clones would take forever for big repos.

### Pure remote-only (no local-path optimization)

Always go through `gh api` / `git fetch`, never read local working
tree. Rejected as the *primary* mode but kept as a fallback. The
loss is real: when Chazz is hacking on a feat branch with uncommitted
changes, the orchestrator should be able to *see* that on his laptop.
Decision below preserves that as an optimization, not a requirement.

## Consequences

**Positive**

- Mobile works. Read-skills (`/brief`, `/status`, `/onboard`,
  `/sync-check`) and write-skills against orchestrator artifacts
  (`/decision`, `/feature`, `/migration`) all work from any device with
  GitHub auth.
- Multi-person works. Brother clones the orchestrator, runs
  `bin/setup`, picks his paths or remote-only — operational
  immediately. Same canonical artifacts; conflicts via PR like any
  other repo.
- The committed manifest is portable. A new clone on any machine has a
  meaningful state document.
- Repo moves are auto-detected via GitHub redirect (already saw this
  work today on `romeoai2024/realtimefrontend` → `rAI-Software`).
- The kit-upstream port means every future orchestrator instance gets
  this for free.

**Negative / costs**

- Per-op latency. `gh api` / `git ls-remote` are network round-trips;
  `git -C <path>` is local. `/sync-check` will be measurably slower in
  remote-first mode. Acceptable for the gain.
- Implementation work spans both repos. Phased over 5 implementation
  steps in this instance, plus a separate kit-upstream PR.
- Working-tree visibility is lost for any sub-repo not configured in
  `local-paths.json`. When Chazz is debugging on a laptop with WIP, he
  needs to either configure paths or push first to get orchestrator
  visibility. Documented loss, not silent.
- `gh` CLI auth becomes a hard dependency on every machine, including
  mobile. Per-machine PAT setup. Brother needs `rAI-Software` org
  access (separately from local-paths config).
- Kit-upstream port is async. Until claude-orchestrator merges the PR,
  every other orchestrator instance still uses the old design. Not
  blocking — just notable.

**Neutral / notable**

- The kit's `sub-project-registration.md` already documented this
  migration path. We're not inventing the design — we're executing the
  documented "option 4" with a small twist (option 4 + local-path
  optimization).
- The four sanctioned write paths into sub-repos (migration notices,
  doc PRs, task specs, kit install) are unchanged in semantics. They
  just route through `gh` instead of `git -C` for the operations that
  don't need a working tree.
- This is the first kit-level architectural improvement back-ported
  from a real instance. Establishes the pattern documented in the
  kit's "Iterating" section.

## Revisit triggers

Conditions that, if they occur, mean we should re-open this decision:

- **Mobile use case is abandoned AND the orchestrator goes back to
  single-person.** No driver for the complexity remains; could revert
  to path-based for the perf win.
- **`gh api` rate limiting or auth complexity becomes painful enough
  to block normal `/sync-check` workflows.** The fallback (always read
  local) becomes more attractive than the remote-first path.
- **A different macro-CTO platform emerges (Forge, Linear-app, etc.)
  that handles cross-repo state better.** The orchestrator-as-repo
  model itself gets reconsidered — separate decision, but this one
  becomes moot.

## Affects

- **Sub-repos:** all four (api, web, ios, devops) — manifest entries
  reformat (no behavioral change to the sub-repos themselves).
- **Contract files updated:** none.
- **State files restructured:** [`state/manifest.md`](../state/manifest.md),
  [`state/sub-repos/*.md`](../state/sub-repos/), new
  `.claude/local-paths.json` (gitignored).
- **Skills updated:** all skills that read sub-repo state — primarily
  `/sync-check`, `/status`, `/brief`, `/onboard`, `/register`.
- **New artifacts:** `bin/setup` (or `/setup` skill).
- **Migrations triggered:** none for sub-repos. The orchestrator-internal
  migration is tracked via this ADR + the implementation phase plan;
  doesn't warrant a `/migration` since it's not cross-sub-repo state.
- **Kit upstream:** `ChazzCoin/claude-orchestrator` — kit-managed file
  changes ported via separate PR. Code touch under explicit user
  override; AUDIT entry to be filed when that PR lands.
- **Repo transfer:** `ChazzCoin/rai-orchestration` →
  `rAI-Software/rai-orchestration` via `gh repo transfer`. GitHub
  auto-redirects existing references.

## References

- Kit's [`.claude/sub-project-registration.md`](../.claude/sub-project-registration.md)
  — "Future-proofing — when to migrate to option 4"
- Kit's [README.md "Iterating"](https://github.com/ChazzCoin/claude-orchestrator)
  — pattern for instance → kit propagation
- This session's [open-questions.md](../open-questions.md) entry for
  the three-orgs topology — partially resolved by the move to
  `rAI-Software`.
