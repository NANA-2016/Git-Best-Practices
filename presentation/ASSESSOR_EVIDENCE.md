# Assessment submission — verified evidence index

**Public GitHub repository:** [NANA-2016/Git-Best-Practices](https://github.com/NANA-2016/Git-Best-Practices)  
**Full commit history:** [Browse all commits on `main`](https://github.com/NANA-2016/Git-Best-Practices/commits/main/)  
**Feature-branch PR (merged):** [Pull Request #2](https://github.com/NANA-2016/Git-Best-Practices/pull/2)  
**Presentation:** [PDF with original screenshots](Git_Best_Practices_Presentation.pdf) · [Editable PowerPoint](Git_Best_Practices_Presentation.pptx) · [Presenter notes](PRESENTER_NOTES.md)

This file is intended to be readable **directly in GitHub**, with no separate screenshot-folder download needed.

## 1. Repository setup and full history

- [Repository files](https://github.com/NANA-2016/Git-Best-Practices): `README.md`, `app.py` and `.gitignore`.
- [Initial commit `d7b65ea`](https://github.com/NANA-2016/Git-Best-Practices/commit/d7b65ea07a80a8379b856fb0833a822cd41546aa).
- [Full `main` commit history](https://github.com/NANA-2016/Git-Best-Practices/commits/main/).

![Public repository and initial setup](https://github.com/user-attachments/assets/22210ae1-42ef-4681-b40d-12d85353e45b)

## 2. Feature branch → merged pull request

- Branch: `feature/project-setup`.
- Target: protected `main`.
- [Merged PR #2](https://github.com/NANA-2016/Git-Best-Practices/pull/2), [changed files](https://github.com/NANA-2016/Git-Best-Practices/pull/2/files), [merge commit `f32ad14`](https://github.com/NANA-2016/Git-Best-Practices/commit/f32ad140007f16f8cc55b8d84bc716c280124212).
- After merge, the feature branch was deleted; history remains in PR #2 and the commit log.

![Feature branch creation](https://github.com/user-attachments/assets/ced4345e-424e-4377-aede-89f2281cb265)

![Pull request and GitHub collaboration](https://github.com/user-attachments/assets/21a0ceca-4421-4018-af21-e741b1d017c1)

## 3. Remote synchronisation and pushing to GitHub

Commands used/explained in the [main README](https://github.com/NANA-2016/Git-Best-Practices/blob/main/README.md): `git remote -v`, `git push -u origin feature/project-setup`, `git switch main`, `git pull origin main`, `git status`. GitHub's published commits and PRs independently demonstrate the remote feature work.

![Terminal Git add commit pull and push](https://github.com/user-attachments/assets/98c69e20-da41-42f9-9c97-12a20ce0826d)

## 4. Review, merge and conflict-handling documentation

Reviewer `NEIL-2019` requested removal of a duplicate README heading. The correction was committed as `7a27481`, approved, and merged in PR #2. This was a **review correction**, **not a merge conflict**.

If a conflict occurs, run `git fetch origin` and `git merge origin/main` on the feature branch, inspect `git status`, edit conflicting files to remove conflict markers, stage with `git add`, finish the merge, test and push. The full procedure is documented in **Section 5 of the root README**.

![PR review and changes](https://github.com/user-attachments/assets/792c844c-68bb-4666-b786-101a6a06dab6)

## 5. GitHub-specific Issues and Releases

- [Completed GitHub Issue #1](https://github.com/NANA-2016/Git-Best-Practices/issues/1) — tracked setup tasks; closed after PR #2.
- [GitHub Release v1.0.0](https://github.com/NANA-2016/Git-Best-Practices/releases/tag/v1.0.0) — release tag for original stable project milestone.
- [Merged documentation PR #3](https://github.com/NANA-2016/Git-Best-Practices/pull/3) — further collaborator-approved documentation improvements.

![GitHub Issues and Releases](https://github.com/user-attachments/assets/ccc2fdf6-8ddd-4b77-bf0d-3d37e339b4e8)

## Accuracy and submission status

These links and embedded images document the **original** Git-Best-Practices repository. PR #2 had **no actual merge conflict**. The PDF and PowerPoint are stored in `presentation/` on the current presentation branch; this submission material becomes available on `main` when PR #4 passes review and is merged.
