## Create a GitHub Repo with SSH

**Before initialising**:

- Install [GitHub CLI](https://cli.github.com/) 
  - `brew install gh`
- Authenticate with GitHub
  - `gh auth login`
- Test connection with SSH
  - `ssh -T git@github.com`

---

1. **Initialise a Git Repo**
  - `git init`
  - `git add .`
  - `git commit -m "Initial commit"`
2. **Create a GitHub Repository** 
  - `gh repo create <repo_name> --public --source=. --push --remote=ssh`
    + `--public` or `--private`
    + `--source=.` create from the current directory
    + `--push` automatically pushes local commits
    + `--remote=ssh` set up origin with an SSH URL
3. **Verify remote**
  - `git remote -v`
  - `git push origin main`

---

## Rename the Repository (SSH)

1. **Update repo name**
  - `gh repo rename <new-repo-name`
2. **Update the remote URL in my local repo**
  - `git remote set-url origin git@github.com:<username>/<new-repo-name>.git`
3. **Verify**
  - `git remote -v`
  - `git push origin main`