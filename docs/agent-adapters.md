# Agent adapter notes

This branch starts the adapter work for Codex, OpenCode, Claude Code, and Qoder.

## Current status

- Codex already exists in `crates/executors/src/executors/codex.rs` and is registered in `CodingAgent`.
- OpenCode already exists in `crates/executors/src/executors/opencode.rs` and is registered in `CodingAgent`.
- Claude Code already exists in `crates/executors/src/executors/claude.rs` and is registered in `CodingAgent`.
- Qoder still needs a confirmed CLI contract before a safe default executor can be merged.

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

## Qoder requirement

Before Qoder can be wired into the same task runner, confirm the local command and whether it supports ACP, app-server, or another non-interactive protocol.

Run one of:

```text
qoder --help
qodo --help
```

Look for flags such as `--acp`, `serve`, `exec`, `run`, `--cwd`, or a documented JSON/stdio protocol.
