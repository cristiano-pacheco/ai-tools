# Issue tracker: Sofa

Implementation tickets follow `docs/agents/ticket-lifecycle.md`. Read it before you work a ticket.

Tickets live in the Sofa workspace with slug `<workspace-slug>`, which holds several projects. `.sofa/config.yaml` selects it for every `sofa` command run in this repo. Use the `sofa` CLI for every operation. Its reference is `sofa <command> --help`.

## Preflight

Run this once per session, before the first tracker call:

```sh
sofa workspace show <workspace-slug> | head -1
c="${SOFA_HOME:-$HOME/.sofa}/config/base.yaml"
echo "env_ws=$SOFA_WORKSPACE actor=${SOFA_ACTOR:-$(sed -n 's/^ *actor: *//p' "$c" | tr -d '"')}"
```

The first line must print the workspace, and the second an empty `env_ws` (it would override `.sofa/config.yaml`) and a non-empty actor. Otherwise stop the tracker operation and tell the user the fix:

- `sofa` is missing: install sofa.
- Exit 1 with a connection error: start sofa with `sofa up`.
- Exit 3: create the workspace, or fix the slug in `.sofa/config.yaml`.
- Exit 4: set `SOFA_API_KEY` or `client.apikey`.
- Non-empty `env_ws`: unset `SOFA_WORKSPACE`.
- Empty `actor`: set `SOFA_ACTOR` or `client.actor`. Every write fails without it (exit 5).

Commands below never pass `--workspace`.

## Output

Read the default output; it is one compact line per ticket: `ID TYPE STATUS P<priority> TITLE`, plus ` @assignee` and ` #label` in lists. `show` adds `assignee`, `parent`, `labels`, `metadata`, one `blocked by <id> <status>` line per blocker, then the description, notes, and comments. Never pass `--json` unless a step below asks for it.

Exit codes: 3 not found, 5 invalid request, 13 conflict (a guard mismatch or a ticket not ready to claim). Exit 13 means the ticket moved, so run `show` again.

## Model

- **Project**: the label `project:<name>` on every ticket, plus the metadata `repo`: the absolute path of its local repository, or its GitHub URL `https://github.com/<owner>/<name>` when it has no local clone. Anything created from this repo gets `project:<project-name>` and `repo=<project-repo>`, even when its work touches other repos. Only `/ai-to-tickets` assigns another project, and only one the conversation named, with its `repo`. The workspace never names a project.
- **Spec**: an epic labelled `spec`, with the spec as its description. `/ai-to-spec` creates the epic alone, and `/ai-to-tickets` adds its tasks as children.
- **Ticket**: a task under a spec, a wayfinding map, or another epic. Only an epic can be a parent; when a skill names a task as the parent, stop and tell the user.
- **State**: a ticket's status, plus the `needs-human` label or a resolution:
  - `open`: ready.
  - `in_progress`: claimed by the assignee.
  - `blocked` + `needs-human`: waits on a person.
  - `closed` + resolution `resolved` or `wontfix`: done. The reason holds the commit SHA or the why.

  Move a ticket only through the operations under Ticket lifecycle.
- **Kind labels**: `spec` on a spec and `wayfinder:<type>` on wayfinding tickets, set at creation.
- **ID**: a positive integer that sofa assigns. Refer to a ticket by its ID.

## Conventions

Pass every multi-line text on stdin through a quoted heredoc (`<<'EOF'`), so the shell leaves backticks and `$` alone.

- **Create a ticket**: prints the new ID; keep it for later edges.

  ```sh
  sofa ticket create "<title>" [--type epic] [--parent <epic-id>] --label project:<project-name>[,<kind>] --metadata repo=<project-repo> --description - <<'EOF'
  ```

  Without `--type epic`, sofa creates a task.
- **Create a spec**: **Create a ticket** with `--type epic --label project:<project-name>,spec`.
- **Create a child ticket**: **Create a ticket** with `--parent <epic-id>`. A child inherits no labels or metadata.
- **Make a ticket a child**: `sofa ticket update <id> --parent <epic-id>`
- **Change a ticket's project**: `sofa ticket label rm <id> project:<old>`, `sofa ticket label add <id> project:<name>`, then `sofa ticket update <id> --metadata repo=<repo>`.
- **Blocking**: `sofa ticket block <id> --by <blocker-id>` adds an edge, and `sofa ticket unblock <id> --by <blocker-id>` removes it. Add edges after every ticket exists. Blockers may belong to other projects. Sofa rejects an edge that would form a cycle (exit 5). A ticket is unblocked when every blocker is closed.
- **List dependents**: `sofa ticket dependents <id>`
- **Read a ticket**: `sofa ticket show <id>`. The `by` on its second line is the reporter, and each comment line names its actor and time.
- **List tickets**: `sofa ticket list --label project:<project-name> --status open` lists oldest first. Narrow it with more `--label` values (all must match), `--parent <epic-id>`, `--type epic|task`, `--assignee <name>`, or another `--status`; drop `--status` for every status. Run **Read a ticket** on hits that need the description or comments.
- **List specs**: `sofa ticket list --type epic --label project:<project-name>,spec`
- **Comment on a ticket**: `sofa ticket comment <id> <<'EOF'`
- **Update a description**: `sofa ticket update <id> --description - <<'EOF'` replaces the whole description. Run **Read a ticket** immediately before, then change only the intended part. Ticking an acceptance criterion turns `- [ ]` into `- [x]`.
- **Close**: post the explanation with **Comment on a ticket**, then run `sofa ticket close <id> --resolution resolved --reason "<one-line reason>" --if-status <current-status>`. Without the guard, closing a closed ticket overwrites its resolution and still exits 0.
- **Reopen**: `sofa ticket reopen <id>` sets `open` and clears the resolution.
- **Delete**: `sofa ticket delete <id>` removes the ticket, its comments, and its blocker edges, with no undo. Reserve it for a ticket that should never have existed, and close the rest.

## Pull requests as a triage surface

**PRs as a request surface: no.** Sofa has no pull requests, so `/triage` covers tickets only.

## Triage roles

`ready-for-agent` is an `open` ticket, so a skill asking for that label needs no label. `wontfix` is **Wontfix**. Sofa holds no other role; when a skill asks for one, stop and tell the user.

## When a skill says "publish to the issue tracker"

- **A spec** (`/ai-to-spec`): **Create a spec**, with no children.
- **A ticket graph** (`/ai-to-tickets`): **Create a child ticket** for each ticket under the spec epic, or under the epic the user named, blockers first, then add every **Blocking** edge. A ticket's project is `<project-name>` unless the conversation named another, and every other project needs its `repo`. Show each ticket's project and repo in the breakdown, and ask for whichever the conversation left open. When the source spec is not an epic, stop and tell the user.
- **Anything else**: **Create a ticket**.

## When a skill says "fetch the relevant ticket"

Run **Read a ticket**.

## When a skill says "resolve a ticket" or "close work"

Run **Resolve** under Ticket lifecycle.

## Ticket lifecycle

`docs/agents/ticket-lifecycle.md` defines the states and who moves a ticket between them. Each operation below makes one move.

A `blocked` ticket keeps its dependents blocked. An `--if-status` or `--if-assignee` guard writes nothing on a mismatch and exits 13.

- **Check a named ticket**: `sofa ticket show <id>`. The ticket is claimable when its line shows `task open`, it has no `assignee` line, its labels hold `project:<project-name>`, and every `blocked by` line ends in `closed`.
- **Next ticket**: `sofa ticket ready --epic <spec-id> --label project:<project-name>` lists the open, unassigned tasks under the spec with no open blocker. The first line is next.
- **Claim**: `sofa ticket claim <id>` sets `in_progress` with you as assignee, and exits 13 when the ticket is not ready or someone else won it. Exit 0 confirms the claim.
- **Resolve**: post the resolution comment with **Comment on a ticket**, then `sofa ticket close <id> --resolution resolved --reason "resolved: <commit-sha>" --if-status in_progress`. The printed line must show `closed`. Closing unblocks the dependents.
- **Needs a person**: post the failure comment with **Comment on a ticket**, then `sofa ticket update <id> --status blocked --assignee "" --if-status in_progress` and `sofa ticket label add <id> needs-human`.
- **Person clears**: `sofa ticket update <id> --status open --if-status blocked`, then `sofa ticket label rm <id> needs-human`.
- **Release an abandoned claim**: `sofa ticket update <id> --status open --assignee "" --if-status in_progress`
- **Wontfix**:
  1. Run **List dependents**. Closing this ticket would unblock them, so each dependent must already be `wontfix`, or lose its edge through `sofa ticket unblock <dependent-id> --by <id>`.
  2. Run `sofa ticket close <id> --resolution wontfix --reason "<why>" --if-status <current-status>`, then `sofa ticket label rm <id> needs-human`.

## Wayfinding operations

Used by `/wayfinder`. The **map** is an epic, and its **child** tasks are the tickets. Maps and their tickets carry only `wayfinder:` labels plus the project label. They skip the ticket lifecycle: a ticket stays open until resolved and belongs to its assignee.

- **Map**: **Create a ticket** with `--type epic --label project:<project-name>,wayfinder:map` and the map description: Destination, Notes, Decisions so far, Not yet specified, Out of scope.
- **Child ticket**: **Create a child ticket** under `<map-id>` with the label `wayfinder:<type>`, where `<type>` is `research`, `prototype`, `grilling`, or `task`.
- **Blocking**: **Blocking** under Conventions, with every blocker inside the map, in a second pass once every ticket has an ID.
- **Frontier query**: `sofa ticket ready --epic <map-id>` drops tickets with an open blocker or an assignee. The first line wins. For a named ticket, run **Check a named ticket**.
- **Claim**: **Claim** under Ticket lifecycle, as the session's first write.
- **Map update**: **Update a description**.
- **Resolve**: post the answer with **Comment on a ticket**, run `sofa ticket close <id> --resolution resolved --reason "<gist>" --if-status in_progress`, then append `- **<title>** (<id>): <gist>` to the map's Decisions so far. Link assets, such as a research branch, in a comment.
- **Out of scope**: `sofa ticket close <id> --resolution wontfix --reason "out of scope: <why>" --if-status <current-status>`, then append `- **<title>** (<id>): <gist>, <why>` to the map's Out of scope.
- **Invalidated ticket**: update its description, close it with the reason, or **Delete** it when it should never have existed.
