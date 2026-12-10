# Presenter notes — Git workflow and basic commands

Use the PowerPoint or PDF in this folder. Allow roughly 8–12 minutes for all 16 slides.

1. **Introduction:** Explain that this is a public repository demonstrating Git and GitHub workflows.
2. **Objectives:** Introduce the assessment criteria and evidence mapping.
3. **Setup:** Identify `app.py`, `.gitignore`, `README.md`, and the initial commit.
4. **Git basics:** Explain staging, atomic commits, `git status`, and commit messages.
5. **Feature workflow:** Follow Issue #1 → feature branch → commits → PR #2 → review → merge.
6. **Branch graph:** Show how merge commits retain feature history after branch cleanup.
7. **Remote sync:** Demonstrate `git pull origin main` and a clean, up-to-date working tree.
8. **Pull requests:** Describe the two approved and merged PRs.
9. **Code review:** Explain reviewer NEIL-2019's feedback and subsequent approval.
10. **README:** Find the branching, remote push/pull, PR review, and conflict-resolution sections.
11. **Issue:** Show the completed tasks and automatic closure.
12. **Release:** Explain tag `v1.0.0` and its stable historical commit.
13. **Branch protection:** Show the GH013 rejection of a direct push to `main`.
14. **Commit history:** Identify `f32ad14` and `ff33f29` and the feature commits.
15. **Evidence index:** Explain how a reviewer can verify the work from GitHub.
16. **Summary:** Distinguish proven GitHub work from the unknown reason for the external assessment score.

**Possible questions:** Why delete a feature branch? Its commits remain in the merged history. Fetch vs pull? Fetch retrieves remote data, while pull also integrates it. Was there a merge conflict? No, only review feedback. Why is newer documentation not in v1.0.0? That tag predates PR #3.
