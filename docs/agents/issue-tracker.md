# GitHub issue tracker

Issues and specs live in GitHub Issues for `dinayuil/ck3_waifu_marriage_settings`. Use `gh` from the repo root. Verify the target with `gh repo view --json nameWithOwner` before writing. If `gh` resolves another repo, set `--repo` to this repo explicitly.

## Issue operations

- **Create** with `gh issue create --title "..." --body-file <file>`.
- **Read** with `gh issue view <number> --json number,title,body,labels,comments`.
- **List** with `gh issue list --state open --json number,title,body,labels,comments`. Adjust `--state` and add `--label` as needed.
- **Comment** with `gh issue comment <number> --body "..."`. Use `--body-file <file>` for multiline comments.
- **Label** with `gh issue edit <number> --add-label "..."` or `--remove-label "..."`.
- **Close** by posting the explanation as a comment, then running `gh issue close <number>`.

When a skill says to publish to the issue tracker, create a GitHub issue. When it says to fetch a ticket, read the issue and its comments.

## Sub-issues and blockers

- **Link a child** with `gh issue create --parent <parent> ...` or `gh issue edit <parent> --add-sub-issue <child>`. Where sub-issues are unavailable, put `Part of #<parent>` at the top of the child's body.
- **Add blockers** with `gh issue create --blocked-by <n>,<n> ...` or `gh issue edit <child> --add-blocked-by <blocker>`. Where native dependencies are unavailable, put `Blocked by: #<n>, #<n>` at the top of the child's body.
- **Check blockers** with `gh issue view <n> --json blockedBy --jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`. An issue is ready to start when all its blockers are closed.
- With an older `gh` that lacks these flags, use `gh api --method POST 'repos/{owner}/{repo}/issues/<parent>/sub_issues' -F sub_issue_id=<child-id>` for sub-issues and `gh api --method POST 'repos/{owner}/{repo}/issues/<child>/dependencies/blocked_by' -F issue_id=<blocker-id>` for blockers. Get numeric database IDs with `gh api 'repos/{owner}/{repo}/issues/<n>' --jq .id`.

## Pull requests as a triage surface

**PRs as a request surface: no.**

When set to `yes`, use the issue triage labels and states for external PRs.

- **Read** with `gh pr view <number>`, `gh pr view <number> --comments`, and `gh pr diff <number>`. GitHub shares one number space across issues and PRs, so resolve a bare number with `gh pr view` first and fall back to `gh issue view`.
- **List external PRs** with `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`.
- **Update** with `gh pr comment`, `gh pr edit --add-label` or `--remove-label`, and `gh pr close`.

## Wayfinding operations

- **Map** issues carry `wayfinder:map` and hold Notes, Decisions-so-far, and Fog.
- **Child tickets** are sub-issues labeled `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`, or `wayfinder:task`. If sub-issues are unavailable, list children in a task list on the map.
- **Find available work** by listing open children in map order and finding the first whose blockers are closed.
- **Claim** a ticket with `gh issue edit <n> --add-assignee @me` as the session's first write.
- **Resolve** by commenting with the outcome, closing the ticket, and adding a short summary and link to Decisions-so-far on the map.
