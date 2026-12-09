# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues. Use the `gh` CLI for all operations.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Make an issue a sub-issue of a parent**: `gh issue create --parent <parent> ...`, or `gh issue edit <parent> --add-sub-issue <child>` afterwards (`gh` 2.94+). Older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>` (database id, as in **Blocking** below). Without sub-issues, put `Part of #<parent>` at the top of the child body.
- **Blocking**: GitHub's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `gh issue create --blocked-by <n>,<n> ...` or `gh issue edit <child> --add-blocked-by <blocker>` (`gh` 2.94+). Older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, where `<blocker-db-id>` is the blocker's numeric **database id** (`gh api repos/<owner>/<repo>/issues/<n> --jq .id`, _not_ the `#number` or `node_id`). Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Count open blockers**: `gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by` (open blockers only; 0 means startable). `gh issue view <n> --json blockedBy` also lists closed blockers, so filter it: `--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`.
- **Comment on an issue**: `gh issue comment <number> --body "..."`
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Close**: post the explanation with `gh issue comment <number> --body "..."`, then `gh issue close <number>`. On an already-closed issue, `gh issue close --comment` drops the comment and still exits 0.

Infer the repo from `git remote -v`; `gh` does this automatically when run inside a clone.

File issues only into the user's own repo. Never file into `mattpocock/skills` (the repo these skills come from) unless the user owns it. In a fork, `gh` can default to the upstream parent, so before the first `gh issue create` of a session, check the target with `gh repo view --json nameWithOwner` and confirm it with the user if it is not their repo.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents:

- **Read a PR**: `gh pr view <number>`, then `gh pr view <number> --comments` (off a TTY, `--comments` prints only the comments, not the body), and `gh pr diff <number>` for the diff.
- **List external PRs for triage**: `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`.
- **Comment / label / close**: `gh pr comment`, `gh pr edit --add-label`/`--remove-label`, `gh pr close`.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either: resolve with `gh pr view 42` and fall back to `gh issue view 42`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

Rules for every issue:

- **Language**: All issues must be written in Spanish. Chilean terms without a good translation, like "cartola", "CAE (crédito aval del estado)" or UF (unidad de fomento), stay the same and are defined in [GLOSSARY.md](../../GLOSSARY.md).
- **Milestone**: All issues must belong to a milestone. To assign an Issue to a milestone, using `gh`, use the flag `--milestone <name>`. For example, when creating an Issue: `gh issue create --title "..." --body "..." --milestone "..."`. To consult what are the available milestones use `gh api 'repos/{owner}/{repo}/milestones?state=all' --jq '.[] | "\(.number)\t\(.title)"'`
- **Mode label**: Every issue has exactly one of three modes, set by a label. If an issue seems to need two modes (one part for the user and another that Claude could take on), split it. The labels are:
  - `modo:solo`: Default mode. The user solves the issue on their own, and Claude only offers hints when explicitly asked.
  - `modo:guiado`: For topics the user knows little or nothing about. It starts with a lesson using Matt Pocock's "teach" skill (`/teach`), after which the user solves the issue on their own, with the same kind of guidance as in `modo:solo`.
  - `modo:delegado`: For issues with no learning value (e.g., boilerplate, test data). Claude does all the work.
- **Triage label**: Details live in [docs/agents/triage-labels.md](../agents/triage-labels.md). `modo:solo` and `modo:guiado` use `ready-for-human`; `modo:delegado` uses `ready-for-agent`. This overrides any default label set by a skill (e.g. `/to-tickets` applying `ready-for-agent`).
- **Security label**: `seguridad` is independent of the mode label: add it on top of the mode, whichever it is. The label has three effects: Claude explains the concrete threats before work starts; Claude may propose the exact code or config (the user still types it and must explain every line); and the merge requires `/code-review` plus `/security-review`. The second effect relaxes the hint ladder, so the label has a learning cost: apply it only where all three effects pay off.

  Apply it when either is true:
  1. **The issue produces something with attack surface**: code or config that runs, handles secrets, or controls access. Examples: a CI workflow that reads untrusted input (a pull request title) or holds token permissions; the secret-scanning hook; `docker-compose.yml` with `.env`; Cloudflare Access; backup encryption and restore; `hogar-api` authentication and authorization; how the Actual password is stored; push subscriptions.
  2. **The issue is threat analysis**: the threat model and its revisions.

  Do **not** apply it when the issue only _talks about_ security (an ADR, the README, other prose) or changes settings with no diff to review (rulesets and repo settings in the GitHub UI). Cover those risks with explicit acceptance criteria instead:
  - Prose published in this public repo: a check that it contains no personal data, names, domain, emails or cloud resource identifiers.
  - Settings with no diff: a check that proves the setting works (e.g. a direct push to `main` is rejected) and a read-back with `gh api`.
  - Dependency installs: the lockfile is committed and install scripts are reviewed.
  - Forms where people paste content (e.g. the Bug form): a warning not to paste secrets or personal data.

  Issues with the label always include these acceptance criteria: Claude explained the concrete threats before starting; the user can explain every line; the PR passed `/code-review` and `/security-review`.

- **Blocking**: Read the [**Blocking** section on Conventions](../agents/issue-tracker.md#conventions)
- **References to repo files and folders**: In an issue's body, every reference to another file or folder in the repo must be an absolute GitHub URL. The link text is the full path from the repo root, not just the name, so same-named files in different folders (e.g. two `README.md`) stay distinguishable.
  - Files: `[docs/agents/issue-tracker.md](https://github.com/<OWNER>/<REPO>/blob/main/docs/agents/issue-tracker.md)`
  - Folders: `[docs/agents/](https://github.com/<OWNER>/<REPO>/tree/main/docs/agents)`

  `<OWNER>` and `<REPO>` are placeholders: replace them with the real owner and repository names (e.g. `acme/widgets`). They are not filled in automatically. Only link files and folders that already exist on `main` at the time of writing. For anything that doesn't exist yet, write its full path as inline code, with no URL: `docs/agents/new-file.md`.

Task issues use these body sections, in this order. They **replace** any issue body template brought by a skill (e.g. the one in `/to-tickets`). Copy the headings literally, in Spanish:

1. `### Contexto`: why the task exists and what it is part of.
2. `### Objetivo de aprendizaje`: what the user should understand or be able to do after solving it. For `modo:delegado`, write "No aplica".
3. `### Criterios de aceptación`: a GitHub task list (`- [ ]`) of verifiable outcomes.
4. `### Recursos`: reading to do before starting.

Specs and bug reports don't use these sections.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `gh issue create --label wayfinder:map`.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (see **Make an issue a sub-issue of a parent**). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: list the map's open children (`gh issue list --state open`, scoped to the map's sub-issues / task list), drop any with an open blocker (see **Count open blockers**, or an open issue in the `Blocked by` line) or an assignee; first in map order wins.
- **Claim**: `gh issue edit <n> --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment <n> --body "<answer>"`, then `gh issue close <n>`, then append a context pointer (gist + link) to the map's Decisions-so-far.
