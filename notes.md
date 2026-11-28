# My workspace notes

I created this file on my computer. My next step is to share it with GitHub.

## Development and Course Audit Notes

Audited on 2026-11-28 against the official [Prompt Engineering 2026 course](https://prompt-engineering-a59a57.gitlab.io/#start), its Session 01–03 pages, and its [workspace checklist](https://prompt-engineering-a59a57.gitlab.io/downloads/workspace-checklist.txt).

## Repository evidence

- Repository: `kursatorun/my-first-workspace`; branch `main`; remote `origin` points to `https://github.com/kursatorun/my-first-workspace.git`.
- At the start of the audit, local `main` and `origin/main` were at `57df143` (`Update portfolio with completed university projects`) and the working tree was clean. The remote branch still points to that commit.
- Git is installed (`2.56.0.windows.4`), a Git author name and email are configured, and the repository has a local `.git` directory.
- The tracked files at the start were `README.md`, `index.html`, and `styles.css`. There was no `notes.md`, course brief, JavaScript file, build configuration, or test configuration.
- The site is static HTML/CSS with no local JavaScript or package manifest; `index.html` does link to Google Fonts and includes system-font fallbacks.
- The published portfolio loads at `https://kursatorun.github.io/my-first-workspace/` and displays the four project cards and their links. The `main` branch has the matching site files at the repository root.
- This audit added the `VS Code` and `AI coding agent` skill labels to the existing Developer Tools card in `index.html`, to cover the skills named in the Session 03 brief. It also created this `notes.md`. These two changes are local, uncommitted, and unpublished; `README.md`, `styles.css`, and project links were not changed.
- The local page was checked at 320, 375, 600, 768, and 1440 CSS pixels: it has one project column on mobile, two on desktop, no horizontal overflow, and no broken in-page links.
- The course website displayed its default unchecked progress counters when opened. No course checkboxes were changed.

## Development process visible in Git

| Date | Commit | Evidence in the commit |
|---|---|---|
| 2026-10-22 | `8a982b0` — Initial commit | Added `README.md`. |
| 2026-10-22 | `f3ebaaa` — Update README with personal introduction and project info | Updated `README.md` with personal introduction and project information. |
| 2026-11-27 | `7c0da69` — Create personal portfolio | Added `index.html` and `styles.css` for the portfolio. |
| 2026-11-27 | `fe51daf` — Update portfolio and contact information | Updated the portfolio HTML and CSS. |
| 2026-11-28 | `58925a1` — Add university projects to portfolio | Updated the project section and related styles. |
| 2026-11-28 | `57df143` — Update portfolio with completed university projects | Updated project names and descriptions and adjusted a narrow-screen style. |

The history also contains agent-host checkpoint, start, and turn entries (`905e7f7`, `b717bd0`, `fc41ae3`, `4439ee5`, and `b5429ff`). Their messages are host/session metadata; they do not prove that a particular course prompt was used or that a user reviewed a diff. No commits were created or rewritten during this audit.

## Session audit

| Session | Evidence found | Remaining evidence or action |
|---|---|---|
| **01 — GitHub & your workspace** | The public personal repository exists with a root `README.md`; the current local clone has the correct `origin`, is on `main`, and was clean at the start of this audit. Git runs and an author identity is configured. The workspace is open in VS Code. | Repository state does not prove email verification, the original repository-creation settings, when/how Git and VS Code were installed, whether VS Code was restarted, or that the “Git: Clone” flow was used. Demonstrate opening the GitHub profile and repository/README in VS Code if required by the instructor. |
| **02 — Files, commits & sync** | `notes.md` now exists in the repository root and records the real commit history and audit findings. The current Git status identifies it as untracked. | The `Add workspace notes` commit and push have not been made. The instructed GitHub-side `README.md` edit and subsequent local pull have not been performed. The repeat local edit/commit/push loop has not been performed. |
| **03 — Agents & your first live site** | The existing site has a title, personal introduction, `index.html`, and `styles.css`; the skills card now names GitHub, VS Code, and AI coding agents. The repository and published site exist, and the published page includes the prior project update. | The exact course agent brief, Copilot sign-in/Manual permission state, and a learner-made text edit cannot be established from repository evidence. The new skill-label edit is not yet committed or live. The published URL works, but the GitHub Pages `main` / `/ (root)` setting was not independently confirmed. |

## Manual steps still required

1. Review the local `index.html` diff and `notes.md` in VS Code Source Control. Decide whether to stage, commit, and push them; then confirm the files appear on GitHub. No commit or push was made here.
2. In GitHub’s web editor, perform the Session 02 README edit and commit it on `main`; then use VS Code’s **Pull** and confirm the new line arrives locally. This remote-to-local practice was deliberately not simulated by editing the local README.
3. Perform the Session 02 repeat loop with a sentence of your own in `notes.md`: save, review, stage, commit, push, and verify it on GitHub.
4. In VS Code, confirm the agent is signed in, the correct repository is open, and the course’s requested Agent/Manual settings are selected. Personally make the separate text edit called for in Session 03 and be ready to explain it alongside an agent-made change.
5. In repository **Settings → Pages**, confirm the course’s required `main` branch and `/ (root)` publishing source. After deciding to commit and push the local site change, wait for a successful Pages deployment and verify the updated skill labels at the published URL.
6. Mark the course’s interactive checkboxes only after completing and demonstrating each step; they were left unchecked during this audit.
