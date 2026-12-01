# autofix-challenges — Backlog plan

As of 2026-11-28, refreshed 2026-12-01 against origin. Tier 6.
Tracker: GitHub AFixt/autofix-challenges (default main; PRs go to develop).
Sources read 2026-12-01: 1 open issue (#10), 1 open work PR (#16), memory
`backlog/github/AFixt__autofix-challenges.md`, package.json, package-lock.json,
`npm view` for the two React ESLint plugins, origin/develop@1874797
(2026-11-22, PR #11) and origin/main@2aa63f2 v0.0.1 (2026-11-22).

## Goal

ESLint and @eslint/js move to 10 (#10) with an unchanged, green
`npm run check`.

## Definition of Done

- [ ] #10 closed: `eslint` ^10 and `@eslint/js` ^10 on develop, via a merged
  PR.
- [ ] `npm run check` passes on develop (eslint `--max-warnings 0`, knip,
  vite build).
- [ ] The 30-route smoke (home plus the 29 demos in App.jsx) shows no DOM
  diff between base and head.
- [ ] `npm audit` reports no advisory that develop does not already have.

Nothing outside this list is required for Done.

## Current state

- Measured (issue): eslint 9.39.5 -> 10.15.0 and @eslint/js 9.39.5 -> 10.0.1
  are the only outdated packages. eslint 10.16.0 is now `latest`, but it was
  published 2026-11-27, inside the 7-day release-age window.
- Plugin support is confirmed: `eslint-plugin-react-hooks@7.1.1` peers
  include `^10.0.0` and `eslint-plugin-react-refresh@0.5.8` peers `^9 || ^10`.
  Both are already the locked versions.
- PR #16 (opened 2026-12-01, base develop) does the upgrade for #10.
  ESLint 10's recommended set adds `no-useless-assignment`, which raised 4
  errors; #16 fixes them by dropping 4 dead initialisers in
  `src/remediation/fixes/`. It is not reviewed yet.
- `npm audit` already reports `cross-spawn` GHSA-ghv9-86vm-4v8m on develop,
  through eslint. It predates #16 and is not part of this plan.
- No tests and no workflows. The gate is `npm run check`, run by
  `.githooks/pre-push`.
- Karl's main checkout is on main, level with origin/main, with a clean
  status. Treat it as his: work in a worktree.

## Finish first: existing work

- PR #16: review and merge it. It is the whole of the only work item.

WIP rule: at most 1 open work PR.

## Work items (in order)

Milestone 1 — ESLint 10

- #10 Upgrade ESLint to 10, via PR #16. Done when: #16 is merged after a
  recorded review verdict, and the Done list above holds on develop.
  Verify: `npm run check`, then `vite preview` on base and head plus headless
  Chrome `--dump-dom` on every route in App.jsx, diffed (memory method).
  Size: M. Depends on: nothing outstanding.

## Close or defer (not in this plan)

None.

## Decisions needed from Karl

None. If review of #16 finds that ESLint 10 needs more than a minimal code
change, the item stops and the issue records the blocker.

## Guardrails against drift

- New issues filed after 2026-11-28 do not enter this plan unless they block
  a Done line.
- No refactors, upgrades or "while I'm here" changes beyond the listed items.
- Each PR maps to one listed item and names its issue: a closing reference
  for a full fix, "Part of" for a partial one.
- Change this plan only by editing it with a dated Change log line stating
  why.
- Stop condition: when every Done line is checked, stop and report.
- Do not fix new lint findings by disabling rules. Fix the code or stop and
  ask.
- Work in a worktree; never in Karl's main checkout.

## Risks

- Resolved: plugin support for ESLint 10 (see Current state).
- Realised and handled in #16: ESLint 10 flagged 4 `no-useless-assignment`
  errors. Mitigation: the review of #16 confirms the change stays minimal and
  behaviour-neutral.

## Change log

- 2026-11-28: Created from the backlog (1 issue, 0 PRs, no Jira).
- 2026-12-01: Refreshed against origin. develop is at 1874797, not 7b1d94a;
  PR #16 now carries #10; plugin support confirmed; the stale note about
  unpushed commits in Karl's main checkout and the three local branches was
  removed (main is level with origin, and those branches no longer exist).
