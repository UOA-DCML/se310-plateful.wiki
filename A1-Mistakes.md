# Assignment 1 Mistakes

### **Unsquashed Commits** Creating Messy History
In the early stages of development, we merged pull requests without squashing, which resulted in long chains of micro-commits such as “fix lint” or “typo fix.” This cluttered the commit history, made it harder to review changes, and reduced overall readability. The main reason this happened was unfamiliarity with GitHub’s “Squash and merge” option and time pressure to get code merged quickly.

**Actions taken:** We changed our branch protection rules to require squash merges into main, and updated our pull request (PR) template to include a reminder to squash before merging so that each PR now contributes one meaningful, well-documented commit.

### **Rebasing Issues** and Conflict Resolutions
Another mistake we encountered was rebasing branches too late, which often caused large and difficult conflicts. We initially worked on long-lived feature branches without syncing regularly with upstream/main. When rebasing at the end, this introduced unnecessary complexity and sometimes led to accidental overwrites of others’ work.

**Actions taken:** To prevent this, we introduced a “sync daily” practice where each member fetches and rebases against upstream/main at the start of their work session. We also encouraged short-lived feature branches with smaller, more focused changes to reduce the risk of conflicts. A dedicated section was added to our CONTRIBUTING guide with clear rebase instructions.

### Accidental Commitment of API Keys increasing Security Risks
At one point, we accidentally pushed an API key stored in a .env file. This mistake occurred because we had not fully set up our .gitignore file and a team member unknowingly committed local configuration files. The result was a potential security risk requiring the immediate revocation of the exposed key.

**Actions taken:** We revoked and rotated the key, removed it from history, and updated .gitignore to exclude .env and related files. To prevent future mistakes, we set up git-secrets as a pre-commit hook to block any commits containing patterns resembling API keys. Finally, we documented a clear workflow for managing environment variables locally and via GitHub Actions secrets.

### Incomplete Pull Request Descriptions
One mistake we made early on was submitting pull requests with bodies that lacked sufficient detail. In several cases, the PR body only contained a short note or a vague summary of changes, and in a few instances, we also failed to reference the associated issue number. This went against the documented requirement that PRs must have a descriptive title, a body that clearly explains the changes, and a direct reference to the relevant issue (e.g., “Fixed synchronization issue, closes #123”).

The main reason for this mistake was a combination of inexperience and time pressure. As a team, many of us were still getting used to best practices in collaborative Git workflows. We assumed that the code changes themselves would be self-explanatory, and did not realise how critical the PR body is for maintaining traceability and context.

**Actions taken:** We added a structured pull request template in GitHub that includes clearly marked sections for “Description of changes,” “Linked issue(s),” and “Testing notes.” This ensures contributors are prompted to include all required information. Also we made sure the team members are reminded during review to check for this before approval. Finally, during one of our meetings, we discussed the importance of good PR descriptions. By aligning expectations, we’ve significantly improved consistency across all team members.

