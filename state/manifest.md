# Sub-repo manifest

Index of registered sub-repos in this company's stack. Authoritative
— the orchestrator consults this file to know what to query, what to
write notices into, and which depth file to read for each.

Update via `/register` or by editing this file directly.

> **The index, not the depth.** Each entry below is metadata only.
> Per-sub-repo accumulated state lives at
> [`state/sub-repos/<name>.md`](../../state/sub-repos/) — that's
> where current branch, HEAD, advertisement, and references to all
> orchestrator artifacts touching the repo live.
>
> **Registration discipline.** See
> [`.claude/sub-project-registration.md`](../../.claude/sub-project-registration.md)
> for the input cases (existing path / GitHub URL / unknown), the
> clone target convention, and the anti-patterns. The orchestrator
> doesn't move existing repos — it adapts to where they live.

## Recommended layout

The orchestrator lives as a **sibling** of the registered sub-repos:

```
~/rAI/                       (this instance lives here)
├── rai-orchestration/       this orchestrator instance
├── rAI-<sub>/               registered sub-repos go here
└── ...
```

Recommended, not required. The manifest stores absolute paths, so
unconventional layouts work — but defaults assume siblings.

## Format

```
## <name>
- **Role:** api | ios | web | devops | other
- **Local path:** /absolute/path/to/repo
- **Git remote:** <url>
- **Default branch:** main
- **Kit-enabled:** true | false | unknown
- **Registered:** YYYY-MM-DD
- **Last synced HEAD:** <sha or "never">
- **Last synced at:** YYYY-MM-DD or "never"
- **State file:** [state/sub-repos/<name>.md](state/sub-repos/<name>.md)
- **Notes:** <one-line — anything that affects how state is queried>
```

**Kit-enabled detection:** `true` if `<local-path>/.claude/foundation.json`
exists with `kit.repo` containing `claude-kit`. `false` if it doesn't.
`unknown` only during the moment between registration and the first
`/sync-check`.

---

## Sub-repos

## api
- **Role:** api
- **Local path:** /Users/chazzromeo/rAI/rai-api
- **Git remote:** git@github.com:rAI-Software/rai-api.git
- **Default branch:** main
- **Kit-enabled:** true
- **Registered:** 2026-05-08
- **Last synced HEAD:** never
- **Last synced at:** never
- **State file:** [state/sub-repos/api.md](state/sub-repos/api.md)
- **Notes:**

## web
- **Role:** web
- **Local path:** /Users/chazzromeo/rAI/realtimefrontend
- **Git remote:** git@github.com:rAI-Software/realtimefrontend.git
- **Default branch:** main
- **Kit-enabled:** true (kit `620ad508`, installed via PR [#5](https://github.com/rAI-Software/realtimefrontend/pull/5) merged 2026-05-08)
- **Registered:** 2026-05-08
- **Last synced HEAD:** never (run `/sync-check`)
- **Last synced at:** never
- **State file:** [state/sub-repos/web.md](state/sub-repos/web.md)
- **Notes:** Repo moved from `romeoai2024/realtimefrontend` to `rAI-Software/realtimefrontend` 2026-05-08.

## ios
- **Role:** ios
- **Local path:** /Users/chazzromeo/ChazzCoin/Raico-Mobile
- **Git remote:** git@github.com:rAI-Software/rai-mobile-ios.git
- **Default branch:** main
- **Kit-enabled:** true (kit `620ad508`, installed via PR [#1](https://github.com/rAI-Software/rai-mobile-ios/pull/1) merged 2026-05-08)
- **Registered:** 2026-05-08
- **Last synced HEAD:** never (run `/sync-check`)
- **Last synced at:** never
- **State file:** [state/sub-repos/ios.md](state/sub-repos/ios.md)
- **Notes:** Streaming feature work merged to main 2026-05-08 (4 commits). `.gitignore` added; `.DS_Store` + `xcuserstate` previously-tracked, now untracked.

## devops
- **Role:** devops
- **Local path:** /Users/chazzromeo/rAI/dockerizer
- **Git remote:** git@github.com:romeoai2024/dockerizer.git
- **Default branch:** main
- **Kit-enabled:** true
- **Registered:** 2026-05-08
- **Last synced HEAD:** never
- **Last synced at:** never
- **State file:** [state/sub-repos/devops.md](state/sub-repos/devops.md)
- **Notes:**

<!--
## api
- **Role:** api
- **Local path:** /Users/<you>/ChazzCoin/<company>-api      (sibling of the orchestrator)
- **Git remote:** git@github.com:<org>/<company>-api.git
- **Default branch:** main
- **Kit-enabled:** true
- **Registered:** YYYY-MM-DD
- **Last synced HEAD:** never
- **Last synced at:** never
- **State file:** [state/sub-repos/api.md](state/sub-repos/api.md)
- **Notes:**
-->
