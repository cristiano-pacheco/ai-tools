# Ticket lifecycle

An implementation ticket is in one of the states below. `docs/agents/issue-tracker.md` maps each state to the tracker's storage and gives the commands. When a step says "move the ticket to `<state>`", apply that mapping.

## States

- `ready-for-agent`: fully specified, waiting to be claimed.
- `claimed`: one agent holds the ticket and works it.
- `needs-human`: the holder stopped because only a person can clear the obstacle.
- `resolved`: done. Terminal.
- `wontfix`: a person dropped the work. Terminal.

## Claim first

Working a ticket starts with claiming it. Do these steps in order, before stating the plan, reading code, creating a branch, or changing any file:

1. Fetch the ticket.
2. Confirm it is claimable: `ready-for-agent`, every blocker `resolved`, and no holder.
3. Claim it with the tracker's **Claim** operation.
4. Read the ticket back and confirm you are the holder.

If any step fails, stop and report the ticket's current state. Never work an unclaimed ticket, and never take over a ticket someone else holds. Reading a ticket without claiming it is only for planning, triage, or review, never for implementation.

Hold the claim until you move the ticket to `resolved` or `needs-human`.

## Transitions

| From | To | Actor | Condition |
| --- | --- | --- | --- |
| `ready-for-agent` | `claimed` | agent | Every blocker is `resolved` and no one else holds the ticket. See [Claim first](#claim-first). |
| `claimed` | `resolved` | the holder | Every acceptance criterion is ticked, every required check passes, the review has no unresolved Standards or Spec findings, and the change is committed. Record the commit SHA and post the resolution comment. |
| `claimed` | `needs-human` | the holder | A person must act. Record the failure comment, release the claim, and keep the branch. |
| `needs-human` | `ready-for-agent` | person | The obstacle is cleared. |
| `claimed` | `ready-for-agent` | person | The holder ended without moving the ticket. Release the claim and keep the branch. |
| `ready-for-agent`, `needs-human` | `wontfix` | person | Every dependent is `wontfix` first, or its blocking edge to this ticket is removed on purpose. |

Every move starts from the exact state in the From column. When the ticket is in any other state, report it and leave it unchanged. Only a person sets `wontfix` or clears `needs-human`. The one exception is an automated rework: a workflow may clear `needs-human` itself when its own doc names the rejection it clears and a limit that holds across sessions, such as one automatic rework per rejection.

## Comments

The resolution comment is the full report you give the person at the end of the session, word for word, posted before the ticket closes, not a summary of it. It opens with what was delivered and the commit SHA, then gives one bullet per fact the person should know: a criterion met differently than written, work left out and why, checks run and their results, review findings fixed, and the state you left behind (such as which environment a config points at). Two sections follow, because these comments feed changes to the coding standards, the lint rules, and the process:

- **What didn't go well**: friction, failed attempts and rework, lint rules you fought (name the linter and the rule), slow or flaky tests, tooling problems, and gaps or ambiguities in the spec or ticket that you had to guess around. Write "nothing notable" only when that is true.
- **Proposals**: concrete changes that would have prevented that friction, each tied to a finding above: a coding-standards rule, a lint setting, a Makefile or script check, or guidance for writing specs and tickets.

It ends with the closing line, `<ticket> resolved <sha>`.

The failure comment records only what went wrong, one fact per line:

```markdown
- needs-human: <the obstacle in one sentence>
- action: <what a person must do>
- review: <file:line> <unresolved finding>
```

Write one `review:` line per unresolved finding, and omit the line when there are none.
