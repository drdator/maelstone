# codex-plan-runner

`codex-plan-runner` is a small shell wrapper around `codex exec` for working through a markdown plan one milestone at a time.

The installed command is `exec-plan`.

It is intentionally plain:

- reads a markdown plan
- asks Codex which milestone is next
- prints `Milestone x of y`
- runs Codex on one milestone
- expects Codex to update that milestone status
- expects Codex to commit the completed milestone
- stops if the worktree is dirty or progress is ambiguous

## Install

From the repository root:

```sh
ln -sf "$PWD/bin/exec-plan" "$HOME/.local/bin/exec-plan"
```

Make sure `~/.local/bin` is on your `PATH`.

## Usage

```sh
exec-plan --plan docs/plans/my-plan.md --effort high
```

Run only one milestone:

```sh
exec-plan --plan docs/plans/my-plan.md --max 1
```

Preview the next milestone without starting work:

```sh
exec-plan --plan docs/plans/my-plan.md --show-next
```

Keep macOS awake while the loop runs:

```sh
exec-plan --plan docs/plans/my-plan.md --caffeinate
```

For fully unattended runs in an already isolated environment:

```sh
exec-plan --plan docs/plans/my-plan.md --dangerously-bypass-approvals-and-sandbox
```

## Plan Format

The parser expects milestone headings and status labels like this:

```md
## Milestone 1: Add the runtime bridge

Status: Not started
```

Supported status values:

- `Status: Not started`
- `Status: In progress`
- `Status: Done`

`exec-plan` prefers an existing `Status: In progress` milestone. Otherwise it chooses the first milestone whose status is not `Status: Done`.

See [examples/plan.md](examples/plan.md).

## Safety Model

`exec-plan` requires a clean git worktree before it starts. After every completed milestone it verifies that:

- Codex reported exactly one final status
- a new commit was created
- no uncommitted changes remain

The milestone lookup uses low reasoning effort, read-only sandboxing, and ephemeral Codex sessions.

Main milestone work defaults to `--sandbox workspace-write`. Use `--dangerously-bypass-approvals-and-sandbox` only when you are running inside an environment that is already isolated.

## Development

Run the project checks:

```sh
scripts/check
```

This project has no package manager dependency.

