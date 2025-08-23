# Assignment 1 Mistakes

### **Unsquashed Commits** Creating Messy History
In the early stages of development, we merged pull requests without squashing, which resulted in long chains of micro-commits. This cluttered the commit history, made it harder to review changes, and reduced overall readability. We believe the main reason this happened was unfamiliarity with GitHub’s “Squash and merge” option.

**Actions taken:** 
- [x] Required **squash merges** into `main` via branch protection.
- [x] Updated the **PR template** to remind contributors to squash before merging.

### **Rebasing Issues** and Conflict Resolutions
Another mistake we encountered was rebasing branches too late, which often caused large and difficult conflicts. We initially worked on long-lived feature branches without syncing regularly with upstream/main. When rebasing at the end, this introduced unnecessary complexity and sometimes led to accidental overwrites of others’ work.

**Actions taken**
- [x] Introduced a **“sync daily”** habit: `git fetch upstream && git rebase upstream/main` before working.
- [x] Encouraged **short-lived, focused branches** to reduce conflict surfaces.
- [x] Added rebase command instructions to `CONTRIBUTING.md`.

### Accidental Commitment of API Keys increasing Security Risks
At one point, we accidentally pushed an API key stored in a .env file. This mistake occurred because we had not fully set up our .gitignore file and a team member unknowingly committed local configuration files. The result was a potential security risk.

**Actions taken** 
- [x] **Revoked and rotated** the exposed key.
- [x] **Removed** the secret from repository history.
- [x] Double check **`.gitignore`** excludes `.env` and any other related files.
- [x] Added checkbox in PR template to double check no secrets are committed. 
- [x] Documented a instructions for using local env files in CONTRIBUTION.md.

### Incomplete Pull Request Descriptions
One mistake we made early on was submitting pull requests with bodies that lacked sufficient detail. In several cases, the PR body only contained a short note or a vague summary of changes, and in a few instances, we also failed to reference the associated issue number. This went against the documented requirement that PRs must have a descriptive title, a body that clearly explains the changes, and a direct reference to the relevant issue (e.g., “Fixed synchronization issue, closes #123”).

The main reason for this mistake was a combination of inexperience and time pressure. As a team, many of us were still getting used to best practices in collaborative Git workflows. We assumed that the code changes themselves would be self-explanatory.

**Actions taken**
- [x] Added a **structured PR template** with sections for *Description of changes*, *Linked issue(s)*, and *Checklists*.
- [x] Reminded reviewers to **check for issue linkage** before approving.
- [x] Discussed expectations in a team meeting to **align on PR quality** and traceability.

