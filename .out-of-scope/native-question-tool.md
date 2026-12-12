# Plain-text-only grilling or single-harness tool lock-in

In this fork, grilling sessions (`/grilling`, `/grill-me`, `/grill-with-docs`, and grilling inside other skills) prefer the host harness's native interactive question UI (such as `AskUserQuestion`, `ask_question`, or `ask_user`), placing the recommended answer first with `(Recommended)` and falling back to plain chat text only when no interactive question tool is available.

Requests to revert the default back to plain-text-only rounds, or to hardcode one vendor's tool schema while dropping the harness-neutral fallback, are out of scope.

## Why this is out of scope

Interactive question UIs let users review frontier recommendations and answer multi-decision rounds cleanly without formatting numbered chat replies by hand, while built-in "Other" or free-text inputs preserve open-ended answers when the user disagrees with the pre-populated options.

At the same time, these skills run across Claude Code, Antigravity, Codex, Copilot, Cursor, and other harnesses that `skills.sh` installs into. Keeping the instruction harness-neutral with a plain-text fallback ensures the skill uses native interactive prompts wherever they exist without breaking in plain chat environments.

If you prefer plain chat text even when your harness provides a question tool, state that preference in your own `CLAUDE.md` or `AGENTS.md` ("when grilling, ask questions in plain chat text instead of using the question tool").
