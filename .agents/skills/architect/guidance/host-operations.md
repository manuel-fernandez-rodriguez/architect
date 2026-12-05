# Guidance: Host Operations

## Terminal command robustness

When terminal usage is optional, prefer native file read/write/update operations
over shell commands.

When terminal usage is necessary, apply these rules across PowerShell and
sh-like shells:

1. Keep commands short, single-purpose, and easy to parse.
2. Avoid large inline payloads and complex multiline constructions that require
   explicit closure.
3. Minimize nested quoting and escaping; prefer argument forms that reduce
   delimiter ambiguity.
4. Split complex operations into small sequential commands instead of one
   monolithic command.
5. Prefer direct file editing via agent capabilities; use shell redirection/
   heredoc-style input only when unavoidable.
6. If a command is canceled, hangs, or appears to be waiting for closure, stop
   and retry with a smaller/simpler command.
7. Validate outcomes at sensible checkpoints (after a small batch of related
   commands), not necessarily after every single command.
8. Do not emit commands that are likely to exceed practical terminal input
   limits.

## Temporary host stability workaround (Visual Studio)

This is a temporary mitigation and may be removed once a better approach is
available.

When the host shows bulk file operation contention (for example `It is not
allowed to run multiple bulk file operations at a time`):

1. Avoid concurrent bulk file operations.
2. Execute file-heavy operations sequentially.
3. Keep operations batched in small groups to reduce lock contention while
   limiting performance impact.
4. Reassess and relax this workaround when host behavior improves or a safer
   concurrent strategy is validated.
