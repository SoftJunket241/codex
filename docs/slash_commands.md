# Slash commands

For an overview of Codex CLI slash commands, see [this documentation](https://developers.openai.com/codex/cli/slash-commands).

## Reload context limits

After editing `model_context_window` or `model_auto_compact_token_limit` in
`config.toml`, run `/reload-context` in an idle chat. Codex reports the usable
window and auto-compaction threshold for the selected model. Use `/status` to
check usage against the new window. The command keeps the same thread and
history, and other chats keep their existing limits.

Removing an override restores the model default. If the current context
would fill the new window, Codex keeps the previous limits. Choose a larger
window or run `/compact` before retrying. Changing the auto-compaction
threshold takes effect on the next turn.

The CLI and app server must both support `thread/context/reload`. When trying
this change alongside an older background server, launch the updated CLI with
`codex --no-daemon` to use its embedded server.
