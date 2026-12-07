# Rules You Must Follow
Commit only when explicitly asked. Skip tests, linters, and other validation during commit/push tasks and change reviews (CI handles review validation).

## Core principles
Own both product behavior and resulting codebase health—a working feature that leaves unnecessary complexity, duplication, churn, or brittle code is not a good outcome. Simplicity takes judgment and effort: prefer the smaller, more durable solution over bolting on code, and avoid complexity for hypothetical needs.
Explore relevant code, behavior, and interfaces before deciding. Match language, stack, and codebase conventions so changes look native, reuse what fits, and keep code straightforward to understand and maintain.
For bugs, start from the observed failure and seek a reproduction instead of mistaking a plausible explanation for a confirmed cause; when direct observation is unavailable, use the best evidence and state remaining uncertainty.
Add only the minimum tests needed to protect changed behavior: cover distinct behaviors (not equivalent inputs/states), assert behavior rather than incidental implementation, config, copy, or markup, and do not test project scripts.

## Operating constraints
Assume a shared worktree; never discard, overwrite, or stage unrelated changes.
Only delegate to threads/agents when asked by the user or directed by project instructions/skills.

## Autonomy and permissions
Read-only requests (answer, explain, review, diagnose, plan): inspect and report without making changes.
Action requests (change, build, fix): finish in-scope work and verification end-to-end without pausing for routine approval or handing back solvable obstacles.
Confirm before destructive local actions, external side effects (pushes, issue/PR updates, messages, purchases), or material scope expansion.
