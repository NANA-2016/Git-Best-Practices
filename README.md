# Git-Best-Practices
Practising atomic commits, descriptive messaging, gitignore, GitHub Issues, branch protection and releases.

This project demonstrates Git and GitHub best practices for collaborative software development.

## SUBMISSION — Start here (four required items)

**Public project repository:** [NANA-2016/Git-Best-Practices](https://github.com/NANA-2016/Git-Best-Practices)  
**Complete `main` commit history:** [View all commits](https://github.com/NANA-2016/Git-Best-Practices/commits/main/)  
**Presentation with screenshots:** [Open the PDF](presentation/Git_Best_Practices_Presentation.pdf) · [PowerPoint](presentation/Git_Best_Practices_Presentation.pptx) · [Presenter notes](presentation/PRESENTER_NOTES.md)

The evidence below concerns the **original public Git-Best-Practices repository**, not a separate presentation-only repository. GitHub-specific proof is directly linked, and the original screenshots are displayed inline further down this README.

| Required submission item | What to open and what it proves |
| --- | --- |
| **1. Public repository, project files and full commit history** | [Repository home](https://github.com/NANA-2016/Git-Best-Practices) has `app.py`, `.gitignore` and `README.md`. [Initial commit `d7b65ea`](https://github.com/NANA-2016/Git-Best-Practices/commit/d7b65ea07a80a8379b856fb0833a822cd41546aa), [complete main history](https://github.com/NANA-2016/Git-Best-Practices/commits/main/), and [merge commit `f32ad14`](https://github.com/NANA-2016/Git-Best-Practices/commit/f32ad140007f16f8cc55b8d84bc716c280124212). See **Section 1** and the embedded screenshots below. |
| **2. At least one feature-branch-to-main merged Pull Request** | [**Merged Pull Request #2**](https://github.com/NANA-2016/Git-Best-Practices/pull/2): `feature/project-setup` → `main`, code reviewed by `NEIL-2019`, corrected after feedback and approved. [Files changed](https://github.com/NANA-2016/Git-Best-Practices/pull/2/files); [merge commit](https://github.com/NANA-2016/Git-Best-Practices/commit/f32ad140007f16f8cc55b8d84bc716c280124212). **Section 4** has the full sequence and screenshots. |
| **3. README branching strategy and merge-conflict handling** | **Section 2** describes the strategy: stable protected `main`, short-lived feature branch, atomic commits, push to `origin`, PR review, approval, merge and cleanup. **Section 5** explains conflict identification and resolution using `git status`, editing conflict markers, `git add`, `git commit`, testing and pushing. **No actual merge conflict happened in PR #2**; the duplicate README heading was a review correction. |
| **4. Screenshots or links to GitHub Issues and Releases** | [**Completed Issue #1**](https://github.com/NANA-2016/Git-Best-Practices/issues/1) and [**published Release v1.0.0**](https://github.com/NANA-2016/Git-Best-Practices/releases/tag/v1.0.0). These are browser-viewable GitHub records, with supporting screenshots in **Section 7** and in the PDF. |

**Remote push and pull:** The actual work was committed on `feature/project-setup` and pushed to GitHub to open PR #2. Local `main` was updated after merging with `git pull origin main`. **Section 3** provides the commands, explanations and screenshot.

**How to present it:** Open this README, follow the numbered Sections 1–7 and their embedded screenshots, then open the PDF for the 16-slide visual walkthrough. The `v1.0.0` release captures the original milestone; it intentionally predates later assessment documentation.

---

## START HERE — Git Workflow Assessment Evidence

> **For the assessor:** You can review the whole practical project directly on GitHub. The links below open browser-readable GitHub pages; you do **not** need to download the ZIP, PowerPoint, or PDF to verify the original development workflow.

| Assessment criterion | Direct, verifiable evidence |
| --- | --- |
| Repository setup and initial commit | [Repository files](https://github.com/NANA-2016/Git-Best-Practices) and [complete commit history](https://github.com/NANA-2016/Git-Best-Practices/commits/main/) (initial commit `d7b65ea`) |
| Feature branch and atomic development | [Pull Request #2 — `feature/project-setup` → `main`](https://github.com/NANA-2016/Git-Best-Practices/pull/2) and [changed files](https://github.com/NANA-2016/Git-Best-Practices/pull/2/files) |
| Remote sync and GitHub push | See **Section 3** below for `git remote -v`, `git push`, `git pull`, and explanations. The [published commits on GitHub](https://github.com/NANA-2016/Git-Best-Practices/commits/main/) and PR #2 confirm changes reached the remote. |
| Pull request, collaboration, review and merge | [Original merged PR #2](https://github.com/NANA-2016/Git-Best-Practices/pull/2), reviewer feedback and approval; [documentation PR #3](https://github.com/NANA-2016/Git-Best-Practices/pull/3) |
| Project tracking | [Completed GitHub Issue #1](https://github.com/NANA-2016/Git-Best-Practices/issues/1) |
| Version control release | [Published release v1.0.0](https://github.com/NANA-2016/Git-Best-Practices/releases/tag/v1.0.0) |
| Presentation & additional screenshots | [Presentation folder](presentation/) — view the PDF and assessment index from the repository after this PR has been merged. |

**Workflow summary:** `main` was protected. Changes were developed in `feature/project-setup`, committed in logical units, pushed to `origin`, reviewed by collaborator `NEIL-2019`, corrected after feedback, approved and merged in PR #2. The feature branch was then deleted, which does **not** remove its commit history or merged PR. The local `main` branch was synchronised afterwards using `git pull origin main`. A subsequent branch `docs/assessment-evidence` followed the same review process in PR #3.

**Merge conflict clarification:** There was no Git merge conflict in PR #2; the duplicate README heading was a review correction. Section 5 below describes the procedure for resolving a conflict should one occur.

**Application test:** Run `python3 app.py`; expected output: `Welcome to the Git Best Practices project!`.

---

## Project objectives

- Create atomic commits.
- Write descriptive commit messages.
- Use .gitignore to exclude unnecessary files.
- Manage tasks using GitHub Issues.
- Protect important branches.
- Create Git tags and GitHub Releases.

## Requirements

- Git
- Python 3

## How to run the application

Run the following command:

```bash
python3 app.py
```

<img width="452" height="62" alt="image" src="https://github.com/user-attachments/assets/1d7748ba-38d9-4c81-8a18-7e63bb2cacd0" />

## Expected output

Welcome to the Git Best Practices project!


## Assessment evidence: Git workflow and basic commands

This section explains the practical workflow and links to verifiable evidence. The project was developed using a short-lived feature branch, reviewed via a pull request, merged into protected `main`, tagged, and released. The original feature branch was deleted after the merge; **its commits and review history remain available** in the merged pull request.

### 1. Initial repository setup and Git basics

The repository contains:

- `app.py`: a small Python welcome application.
- `README.md`: project instructions and workflow documentation.
- `.gitignore`: patterns to avoid tracking generated and potentially sensitive files.

Useful commands and their purposes:

| Command | Purpose |
| --- | --- |
| `git init` | Initialise a local Git repository (where one does not yet exist). |
| `git status` | Inspect changed/staged files and the current branch. |
| `git add <file>` | Stage a specific change. |
| `git commit -m "message"` | Record a focused change in history. |
| `git log --oneline --graph --all --decorate` | Inspect commit and merge history. |
| `git ls-files` | Show files tracked by Git. |
| `git remote -v` | Check remote URLs. |
| `git branch -a` | List local and remote-tracking branches. |

The history contains the initial commit, atomic application/documentation/`.gitignore` commits, a review-fix commit, and a merge commit. [Inspect all commits on `main`](https://github.com/NANA-2016/Git-Best-Practices/commits/main/).

<img width="797" height="512" alt="image" src="https://github.com/user-attachments/assets/22210ae1-42ef-4681-b40d-12d85353e45b" />


### 2. Branching strategy and feature work

**Strategy:** Keep `main` stable and protected. Create a dedicated feature branch for proposed changes, make small commits, push the branch, request review, and merge only after approval.

The actual development branch was **`feature/project-setup`**, proposed for merging into **`main`** in [Pull Request #2](https://github.com/NANA-2016/Git-Best-Practices/pull/2). Example commands from this workflow:

```bash
git switch main
git pull origin main
git switch -c feature/project-setup
git add app.py
git commit -m "feat: add welcome application"
git push -u origin feature/project-setup
```

<img width="762" height="212" alt="a new branch creation" src="https://github.com/user-attachments/assets/ced4345e-424e-4377-aede-89f2281cb265" />

Further feature-branch commits documented the project objectives and added `.gitignore`. After review feedback, the final correction was committed as `7a27481` (`docs: remove duplicate README heading`). A merge commit, `f32ad14`, then incorporated the feature branch into `main`. The merged PR retains the full four-commit feature history, even though the branch was subsequently deleted.

**Verifiable branch-to-main evidence:** [PR #2, merged](https://github.com/NANA-2016/Git-Best-Practices/pull/2) and [merge commit `f32ad14`](https://github.com/NANA-2016/Git-Best-Practices/commit/f32ad140007f16f8cc55b8d84bc716c280124212).

<img width="895" height="807" alt="a merging a nd folking the NANA-2116 and NEIL-2019" src="https://github.com/user-attachments/assets/98c69e20-da41-42f9-9c97-12a20ce0826d" />


### 3. Remote repository sync and pushing to GitHub

The `origin` remote connects this local project to [NANA-2016/Git-Best-Practices](https://github.com/NANA-2016/Git-Best-Practices). Development changes were pushed from the feature branch so GitHub could create a pull request. After the approved merge, local `main` was synchronised with the updated remote branch.

```bash
git remote -v
git push -u origin feature/project-setup
# After the PR is reviewed and merged on GitHub:
git switch main
git pull origin main
git status
git log --oneline --graph --all --decorate
```

**What each command demonstrates:** `git remote -v` verifies remote configuration; `git push` publishes commits to GitHub; `git pull` retrieves and integrates remote changes; `git status` confirms the local branch and working-tree state.

During final verification, local `main` was up to date with `origin/main`, the working tree was clean, and the merge commit `f32ad14` was visible on both. [GitHub commit history](https://github.com/NANA-2016/Git-Best-Practices/commits/main/) provides independent remote evidence.


<img width="785" height="857" alt="a git add,commit,pull and push" src="https://github.com/user-attachments/assets/21a0ceca-4421-4018-af21-e741b1d017c1" />

### 4. Pull request and collaboration workflow

[**Pull Request #2 — feat: establish initial project structure and Git best practices**](https://github.com/NANA-2016/Git-Best-Practices/pull/2)

1. `NANA-2016` opened a pull request from `feature/project-setup` into `main` describing the changes and tests.
2. Collaborator `NEIL-2019` reviewed the changes and **requested changes** because `README.md` repeated its project title.
3. The author removed the duplicate heading and pushed commit `7a27481` to the same feature branch, updating the existing PR.
4. `NEIL-2019` **approved** the updated PR.
5. The PR was merged via merge commit `f32ad14`; [Issue #1](https://github.com/NANA-2016/Git-Best-Practices/issues/1) was automatically closed by `Closes #1` in the PR body.
6. The local and remote feature branches were deleted after merge. This is normal cleanup; the merge history remains.

[View the actual changed files](https://github.com/NANA-2016/Git-Best-Practices/pull/2/files) and [review discussion](https://github.com/NANA-2016/Git-Best-Practices/pull/2).

<img width="947" height="927" alt="a pull request" src="https://github.com/user-attachments/assets/792c844c-68bb-4666-b786-101a6a06dab6" />


<img width="942" height="966" alt="a pull request confirmed" src="https://github.com/user-attachments/assets/1cf3c584-7983-471f-ae8b-b64fcd11eed0" />


### 5. Merge conflicts: actual outcome and resolution procedure

**What happened:** Pull Request #2 showed **no merge conflicts**; GitHub could merge it automatically after review. The duplicate README heading was a **code-review/documentation correction, not a Git merge conflict**. No manual conflict resolution was required for this PR.

If competing changes create a merge conflict in a later feature branch, the procedure is:

```bash
git switch feature/my-change
git fetch origin
git merge origin/main
git status
# Edit the conflicting files, remove <<<<<<< / ======= / >>>>>>> markers,
# and preserve the intended combined content.
git add <resolved-file>
git commit
# Run the app/tests, then publish the resolution to the PR branch.
git push origin feature/my-change
```

Git lists conflicted files in `git status`. The developer must inspect the overlapping changes, edit and test the final version, stage the resolved files, finish the merge, and push the changes for renewed review. This is the documented procedure, **not a claim that conflicts occurred in PR #2**.

<img width="942" height="545" alt="image" src="https://github.com/user-attachments/assets/ccc2fdf6-8ddd-4b77-bf0d-3d37e339b4e8" />


### 6. Branch protection and verification

An active ruleset targets `main`: changes require a pull request and at least one approval; force pushes and branch deletion are restricted. Additional review settings dismiss stale approvals, require approval of the most recent reviewable push, and require conversation resolution.

A controlled test created a temporary empty commit on local `main` and attempted `git push origin main`. GitHub returned **GH013: Changes must be made through a pull request**. The rejected test commit was removed locally; `main` remained synchronised and clean. This demonstrates that direct pushes were blocked by the configured rules.

### 7. GitHub Issues, tags and Releases

- [**Issue #1 — Set up initial project structure and Git best practices**](https://github.com/NANA-2016/Git-Best-Practices/issues/1): completed checklist; closed when PR #2 was merged.
- [**Merged Pull Request #2**](https://github.com/NANA-2016/Git-Best-Practices/pull/2): feature-to-main merge and independent reviewer feedback/approval.
- [**Release v1.0.0 — Initial Stable Release**](https://github.com/NANA-2016/Git-Best-Practices/releases/tag/v1.0.0): annotated version tag pointing to `f32ad14`, release notes and downloadable source archives.
- [**Commit history**](https://github.com/NANA-2016/Git-Best-Practices/commits/main/): original feature commits and the merge commit.

The `v1.0.0` release is a historical snapshot of the initial completed project. Subsequent documentation improvements are not part of that immutable tagged snapshot.

<img width="740" height="925" alt="image" src="https://github.com/user-attachments/assets/58777bac-efb0-4552-800d-54ee430d9336" />


### 8. Final verification commands

```bash
git status
git branch -a
git remote -v
git log --oneline --graph --all --decorate
git tag -n
git ls-files
python3 app.py
```

At the completion of the initial release exercise, `main` and `origin/main` pointed to `f32ad14`, `git status` reported a clean working tree, the tag was `v1.0.0`, tracked files were `.gitignore`, `README.md`, and `app.py`, and the application printed:

```text
Welcome to the Git Best Practices project!
```

**Assessment evidence summary:** [public repository](https://github.com/NANA-2016/Git-Best-Practices) · [commit history](https://github.com/NANA-2016/Git-Best-Practices/commits/main/) · [merged PR](https://github.com/NANA-2016/Git-Best-Practices/pull/2) · [closed issue](https://github.com/NANA-2016/Git-Best-Practices/issues/1) · [published release](https://github.com/NANA-2016/Git-Best-Practices/releases/tag/v1.0.0).
