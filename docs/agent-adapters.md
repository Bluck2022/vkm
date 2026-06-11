# Agent adapter notes

This branch starts the adapter work for Codex, OpenCode, and Qoder.

## Current status

- Codex already exists in `crates/executors/src/executors/codex.rs` and is registered in `CodingAgent`.
- OpenCode already exists in `crates/executors/src/executors/opencode.rs` and is registered in `CodingAgent`.
- Qoder still needs a confirmed CLI contract before a safe default executor can be merged.

## Recommended local command overrides

For local Codex, set the Codex executor `base_command_override` to:

```text
codex
```

The executor appends `app-server` internally.

For local OpenCode, set the OpenCode executor `base_command_override` to:

```text
opencode
```

The executor appends `serve --hostname 127.0.0.1 --port 0` internally.

## Qoder requirement

Before Qoder can be wired into the same task runner, confirm the local command and whether it supports ACP, app-server, or another non-interactive protocol.

Run one of:

```text
qoder --help
qodo --help
```

Look for flags such as `--acp`, `serve`, `exec`, `run`, `--cwd`, or a documented JSON/stdio protocol.
