# MEORA

A one-person indie studio making picture-book apps and games about Meowgli, a ginger kitten raised by corgis on a
farm. The code is written by four AI agents working side by side in one codebase: Claude, Codex, Grok and Gemini.

[meowgli.app](https://meowgli.app) · [X @MeoraWorld](https://x.com/MeoraWorld)

## Shipped

**[Meowgli Books: Kids Read Along](https://apps.apple.com/app/id6822866783)** (iPhone and iPad, free to download).
More than 20 picture books for kids aged 3 to 8 in eight languages. A child reads a page out loud and the app
marks the words already read; speech is recognised on the device and no sound is recorded.

## How it is built

Each agent works in its own terminal tab and its own git worktree of the same repository. A lead agent hands out tasks
as files and merges the results. Shared things (test devices, ports, the signing identity) are leased to one session
at a time, and git hooks stop any process from committing with the wrong identity or pushing history that drops a
neighbour's commits. More than 9,400 commits since September 2026.

Grok is the studio's independent critic: a fresh Grok session reviews plans, code and releases read-only and cannot
write anything back. Before the tools below went public, its review found eight commands that slipped past the git
guard and a way to hide a history rewrite from the push check. All are fixed and covered by tests.

## Open source

**[meora-agent-studio](https://github.com/meoraworld-stack/meora-agent-studio)**: the tools that keep those agents from
wrecking each other's work. Leases on shared resources, git hooks that hold for every process, a Claude Code hook
against destructive git commands, and Grok as a read-only critic. Python standard library only, MIT licence.
