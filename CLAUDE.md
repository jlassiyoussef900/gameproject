# CLAUDE.md

All agent instructions live in AGENTS.md so every AI tool shares one source of truth.

@AGENTS.md

---

# Project status & handoff (keep this section current)

> **Update this section at the end of every working session:** what was done, what is pending, and what to do next. Newest entries go first in the session log.

## Where we are (as of 2026-12-15)

- **Phase:** pre-production. The design docs are complete. **No code yet** (the `game/` Godot project doesn't exist).
- **Repo:** https://github.com/jlassiyoussef900/gameproject. It is **public** (made public so branch protection is free).
- **`main` is protected:** PR required, 1 approving review, stale approvals dismissed, no force-push or deletion, and the rule applies to admins too. You can't approve your own PR, so the other person must approve.
- **Team:** jlassiyoussef900 (owner) and aymnart (Aymen, collaborator with write access; **invitation still pending**).

## Pending right now

1. **Aymen must accept the collaborator invitation:** https://github.com/jlassiyoussef900/gameproject/invitations
2. **PR #1 `docs/full-design` → `main`** (https://github.com/jlassiyoussef900/gameproject/pull/1): the complete design docs. It needs Aymen's review and approval, then a merge. Request him as reviewer once he has accepted (`gh pr edit 1 --add-reviewer aymnart`).
3. After the merge: `git checkout main && git pull` and delete the branch.
4. **Local working tree note:** on the owner's PC, the unstaged changes to `.gitignore`, `AGENTS.md`, `README.md` and several `docs/*.md` files are the *older, spoiler-containing* wording. They must **not** be committed. Discard them (`git restore .`) once the owner confirms.
5. The earlier commit `8996661` (which contained the story bible) was pushed to GitHub before it was amended. It may still be reachable on GitHub by its SHA. If the twist must stay fully secret, ask GitHub Support to purge it from the PR.

## What to do next

1. Finish the pending items above.
2. Settle any doc changes from Aymen's review **before** writing code. The owner wants the docs fully complete first.
3. Start **Milestone 0 — Foundation** ([docs/ROADMAP.md](docs/ROADMAP.md)) on a branch such as `feat/m0-foundation`:
   - Both devs: install the same Godot 4.x stable + export templates, `git lfs install`, Python + `gdtoolkit`.
   - Create `.godot-version`, the `game/` project (Forward+, Jolt), the folder layout from [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), GUT, the localization setup.
   - GitHub Actions CI (lint + tests + Windows/Linux export), then add it as a required status check on `main`.
   - Issue templates (bug / feature / puzzle spec), a PR template, a GitHub Project board.
4. Then M1 (grey-box core prototype over LAN).

## Open decisions (ask the owner, don't invent)

- Final game title (working title: `gameproject`).
- Price and Friend's Pass.
- The lullaby melody.
- Final keeper names (the current ones are working names).
- Where the private story bible lives for the team (shared privately; it is **not** in this public repo).

## Key decisions made (summary; the docs are the source of truth)

- Godot 4 + typed GDScript, Jolt, Forward+. Host-authoritative networking.
- **Online (Steam) or LAN with 2 PCs only.** No same-machine or split-screen co-op. Windows + Linux. The Steam client is required.
- The two playable halves of one being: **Light** (wisp-child) and **Weight** (clay-child). They meet only in the finale. There is **no partner view**.
- Built-in **spirit voice chat** (Steam Voice + effect chain), story-driven **voice-loss zones**, and **glowing marks** (4 symbols).
- Prologue + 5 chapters: Hushed House → Drowned Town → Lightless Deep → Grinding Works → Last Show, each with one keeper with one sense.
- Dark but hopeful. The hidden truth is kept in a **private story bible outside this public repo**. `docs/STORY.md` is gitignored. Never commit it, and never write spoilers into any tracked file (this one included).
- Stop-motion miniature look, minimal ambient music with a lullaby theme. Art comes from packs, AI tools and our own work, all logged in [docs/ASSET_LOG.md](docs/ASSET_LOG.md).
- No deadlines: milestone-based.

## How the owner likes to work

- Docs first, then code. Interview the owner with multiple-choice questions to fill gaps instead of guessing.
- Everything goes through branches + PRs reviewed by the other team member.
- Keep originality: inspired by the genre, never copying an existing game.

## Session log

### 2026-12-15 — Session 1: project setup and design docs
- Created the private GitHub repo `gameproject`, the initial README commit, and pushed `main`.
- Invited `aymnart` as a collaborator (write). The first invite went to the wrong user `aymenart` and was cancelled.
- Wrote the first draft docs (AGENTS.md, CLAUDE.md, docs/*, .gitignore, .gitattributes with LFS) and pushed them to `main`.
- Branch protection wasn't available on a private free repo, so the owner chose to make the repo **public**, then protection was applied to `main`.
- Ran a 10-round design interview and rewrote all docs. Added CHAPTERS.md and ASSET_LOG.md. The story bible was written as `docs/STORY.md`.
- Opened PR #1 (`docs/full-design`) with the complete docs.
- The PR commit was then amended to keep the story private: `docs/STORY.md` was removed from the repo and gitignored, spoilers were replaced in the other docs, and the PR description was updated. A local copy of `docs/STORY.md` remains on the owner's PC only.
- Added this status section to CLAUDE.md.
