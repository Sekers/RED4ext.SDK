# RED4ext.SDK for Cyberpunk 2077 Legacy (1.63 Hotfix 1): guidance for AI agents

**Everything on this branch is for one game version: Cyberpunk 2077 1.63 Hotfix 1** (exe file
version 3.0.72.54038). It's the final Legacy version, the last one before game 2.0, and it gets no
more patches. RED4ext 1.15.0 is the loader for it.

- Judge every change by what it does in game 1.63 Hotfix 1. That something works on game 2.x, or
  that the upstream SDK has it, doesn't show that it works here.
- Don't add support for another game version, and don't move anything to 2.x.

This branch, `game-1.63-hf1-community`, is unofficial. It's the upstream SDK at `046877f9`
("Update addresses and runtime version for patch 1.63 hotfix 1"), its last commit for this game
version, with later fixes ported back.

## Branches

| Name | What it is |
| --- | --- |
| `master` | Upstream's `master`, for the newest game. Never base work for 1.63 on it. |
| `game-1.63-hf1-official` | Upstream's commit for 1.63 Hotfix 1, `046877f9`. Locked. |
| `game-1.63-hf1-community` | `046877f9` and our fixes. Work goes here, or on a short-lived branch from it. |

- Never merge `master` into this branch: it's for game 2.x. Port single commits.
- There are no version tags. A project that uses this branch pins one of its commits.

## Porting a fix

- Use `git cherry-pick -x`, one commit for each fix, so it keeps its author and names the original.
- When you change anything to make it fit, say what in a last line of the commit message:
  `[Community version: ...]`.
- When upstream made the fix inside a larger change for game 2.x, make only the fix, as a commit of
  its own, and name the upstream commit in its message.
- A commit that applies cleanly can still be wrong here. Check each of these:
  - **What it was written on.** Compare the files it changes with the upstream version it comes
    from, for earlier changes it relies on.
  - **What came after it.** Look for later upstream commits that correct it.
  - **The game's own code.** The SDK describes the game's types, offsets, function tables, and
    addresses. Anything it says about the game has to match game 1.63's exe: check it there,
    such as in a disassembly of the exe. This branch finds functions by the fixed addresses in
    `Addresses.hpp`; upstream's later addresses and hashes are for game 2.x.
- Leave out new features and game 2.x's types, unless the owner asks for them.

## Building and checking

- Use the headers alone, or build the sources as a static library with `RED4EXT_STATIC_LIB`, with a
  C++20 compiler, as [README.md](README.md) says.
- Each source file has to compile on its own with current compilers: include every standard header
  a file uses, rather than relying on another header to include it.
- A build that passes says nothing about the game. Say plainly what was tried in game 1.63, and what
  wasn't.

## License

- MIT, as upstream ([LICENSE.md](LICENSE.md)). Ported commits keep their authors.

## Rules

- Commit or push only when the owner says so, for that commit.
- Always call this branch unofficial, and never send its problems to the upstream project.
- No personal data in public files: for local paths, use placeholders such as `<game folder>`.
