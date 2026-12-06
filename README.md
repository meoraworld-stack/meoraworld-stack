# MEORA

MEORA ([meowgli.app](https://meowgli.app) · [X @MeoraWorld](https://x.com/MeoraWorld)) is a one-person indie studio
making picture-book apps and games about Meowgli, a ginger kitten raised by corgis on a farm. Four AI coding agents
work side by side in one repository: Claude, Codex, **Grok**, and Gemini.

## Shipped

**[Meowgli Books: Kids Read Along](https://apps.apple.com/app/id6822866783)** (iPhone and iPad, free to download).
More than 40 picture books for kids aged 3 to 8 in eight languages. A child reads a page out loud and the app
marks the words already read; speech is recognised on the device and no audio is stored.

## How it is built

Each agent works in its own terminal tab and git worktree of the same repository (9,662 commits since September 2026,
as of 2026-12-07). Shared resources (test devices, ports, signing identities) are leased to one session at a time,
git hooks stop any process from committing with the wrong identity or dropping a neighbour's commits, and a session
hand-off guard stops long lead sessions before repeated context compactions.

**Grok Build** is a daily participant in two roles: it runs in its own working tab (launched via `studio/grok_launch.py`
with the model pinned and Claude MCP, hooks, and rules disabled) and runs headless via `studio/council.py` as the
studio's independent, read-only critic (`--permission-mode plan`, `--no-memory`, MCP denied).

## Open source

**[meora-agent-studio](https://github.com/meoraworld-stack/meora-agent-studio)** — the dependency-free Python core
that keeps parallel agents from wrecking each other's work: resource leases, git hooks for every process, a Claude
Code hook against destructive git commands, a session hand-off guard (`guard_handoff.py`), and Grok Build as a
read-only critic and launcher. Pure Python 3 standard library plus `git`, MIT licence.
