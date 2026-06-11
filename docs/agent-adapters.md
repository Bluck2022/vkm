# Agent adapter notes

This branch starts the adapter work for Codex, OpenCode, Claude Code, and Qoder CLI CN (`qoderclicn`).

## Current status

- Codex already exists in `crates/executors/src/executors/codex.rs` and is registered in `CodingAgent`.
- OpenCode already exists in `crates/executors/src/executors/opencode.rs` and is registered in `CodingAgent`.
- Claude Code already exists in `crates/executors/src/executors/claude.rs` and is registered in `CodingAgent`.
- Qoder CLI CN is interactive TUI-first based on its Help screen, so it should not be wired through the Codex/OpenCode app-server path until a server or non-interactive protocol is confirmed.

## Problem found

Several executor defaults are pinned to old npm package versions instead of the user's locally installed and authenticated CLI:

```text
Claude Code: npx -y @anthropic-ai/claude-code@2.1.32
Claude Code Router: npx -y @musistudio/claude-code-router@1.0.66 code
Codex: npx -y @openai/codex@0.98.0
OpenCode: npx -y opencode-ai@1.1.51
```

This can cause vkm to hang even when the local CLI works, because vkm may launch a different binary, version, cache, auth state, or npm resolution path.

## Local-first defaults to apply

Change the executor defaults to prefer the local CLI:

```text
Claude Code: claude
Claude Code Router: claude-code-router code
Codex: codex
OpenCode: opencode
```

Users who need the old pinned npm package can still set `base_command_override` explicitly.

A ready-to-apply patch is included at:

```text
docs/local-cli-defaults.patch
```

Apply it from the repository root with:

```bash
git apply docs/local-cli-defaults.patch
```

## Exact Rust locations

Update these locations:

```text
crates/executors/src/executors/claude.rs
  fn base_command(...)

crates/executors/src/executors/codex.rs
  impl Codex::base_command()

crates/executors/src/executors/opencode.rs
  impl Opencode::build_command_builder()
```

## Recommended local command overrides before the code change lands

For local Claude Code, set:

```text
base_command_override: claude
```

For local Codex, set:

```text
base_command_override: codex
```

The Codex executor appends `app-server` internally.

For local OpenCode, set:

```text
base_command_override: opencode
```

The OpenCode executor appends `serve --hostname 127.0.0.1 --port 0` internally.

## Qoder CLI CN requirement

The intended Qoder integration is Qoder CLI CN / `qoderclicn`, not Qodo.

The Help screen currently shows an interactive terminal UI:

```text
@src/myFile.ts                     Add files / folders as context
!npm run start                     Execute a shell command directly
/commands                          View all available slash commands
Ctrl+J or Ctrl+Enter               Insert a new line
Enter                              Send message
Shift+Tab                          Toggle accept edits mode
Ctrl+Y                             Toggle YOLO mode
Ctrl+C                             Quit application
Full shortcut reference: https://qoder.com.cn/docs/cli/keyboard-shortcuts/
```

This means Qoder CLI CN should be treated as an interactive TUI agent unless its CLI exposes a documented server, ACP, JSON/stdio, or non-interactive execution mode.

Do not add it as a normal `CodingAgent` app-server executor yet, otherwise the UI may show Qoder but tasks can hang waiting for terminal input.

Recommended first safe integration:

```text
Agent: Qoder CLI CN
command: qoderclicn
mode: interactive-terminal
cwd: task worktree
prompt handoff: copy generated task prompt to clipboard or write it to a temporary prompt file
```

A stronger integration can be added later if Qoder CLI CN documents one of:

```text
qoderclicn exec "<prompt>"
qoderclicn run "<prompt>"
qoderclicn serve
qoderclicn app-server
qoderclicn --acp
```

Until then, Qoder should be launched in a real terminal/PTY with the task worktree as `cwd`, not through the existing Codex/OpenCode server clients.
