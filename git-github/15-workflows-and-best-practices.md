# Module 15: Professional Workflows & Best Practices

[⬅ Previous: GitHub Actions](14-github-actions-cicd.md) | [Course home](README.md) | [Next: Troubleshooting & Cheat Sheet ➡](16-troubleshooting-and-cheatsheet.md)

**Level:** Expert · **Time:** 1.5 hours · **Hands-on:** partly

---

## 15.1 Branching strategies: how teams organise branches

### GitHub Flow (simple, most popular for web apps and DevOps)

```
main ──●──────●──────────●──────●──▶  (always deployable)
        \    /            \    /
         ●──●  feature/a   ●──●  fix/b
```

1. `main` is always deployable.
2. Create a short-lived branch for every change.
3. Open a PR, get review, CI passes.
4. Merge to `main` → deploy automatically.

✅ Best for: continuous deployment, small/medium teams, SaaS, infrastructure repos.

### Trunk-Based Development (high-performing teams)

Everyone commits to `main` ("trunk") via **very** small PRs, merged at least daily. Unfinished features hide behind **feature flags**. Releases are cut from trunk.

✅ Best for: mature teams with strong automated tests. Recommended by DORA research for high delivery performance.

### Git Flow (structured, older)

```
main      ──●───────────────●───────▶  (production releases only, tagged)
             \             / \
release        \       ●──●   \
                \     /        \
develop   ──●────●──●───●───────●──▶  (integration)
             \     /     \
feature        ●──●       ●  hotfix/…
```

Long-lived `main` and `develop`, plus `feature/*`, `release/*`, `hotfix/*` branches.

✅ Best for: software with scheduled, versioned releases (mobile apps, installed products, multiple supported versions). ⚠️ Heavyweight for web apps that deploy daily.

### Which one should you pick?

| Situation | Choose |
|---|---|
| Deploy whenever main changes | **GitHub Flow** |
| Experienced team, strong tests, feature flags | **Trunk-Based** |
| Versioned releases, support several versions | **Git Flow** (or GitHub Flow + `release/*` branches) |
| Not sure | **GitHub Flow** |

---

## 15.2 Commit conventions: Conventional Commits

A widely used format that tools can read to generate changelogs and version numbers automatically:

```
<type>(<optional scope>): <description>

[optional body]

[optional footer, e.g. BREAKING CHANGE: … or Closes #12]
```

| Type | Use for |
|---|---|
| `feat` | A new feature (→ MINOR version) |
| `fix` | A bug fix (→ PATCH version) |
| `docs` | Documentation only |
| `style` | Formatting, no code change |
| `refactor` | Code change that's neither feature nor fix |
| `perf` | Performance improvement |
| `test` | Adding/fixing tests |
| `build` | Build system, dependencies |
| `ci` | CI configuration |
| `chore` | Maintenance |
| `feat!` / `BREAKING CHANGE:` | Breaking change (→ MAJOR version) |

Examples:

```
feat(auth): add login with GitHub
fix(api): return 404 instead of 500 for unknown user
ci: cache pip packages in test workflow
docs(readme): add Windows installation steps
feat(api)!: remove deprecated v1 endpoints
```

Tools: **commitlint** (enforces the format in a `commit-msg` hook), **release-please** or **semantic-release** (auto-versioning and changelogs).

### Commit hygiene rules

1. **One logical change per commit.** "Fix bug and reformat 30 files" should be two commits.
2. **Commit often locally, clean up before PR** (interactive rebase, Module 13).
3. **Never commit broken code to `main`.**
4. **Don't commit generated files, dependencies or secrets** (Module 05).
5. **Write messages for humans in 6 months.**

---

## 15.3 Repository hygiene checklist

Every serious repo should have:

| File | Purpose |
|---|---|
| `README.md` | What it is, how to install, run, test, deploy |
| `.gitignore` | Module 05 |
| `.gitattributes` | Line endings, LFS (Modules 05 & 13) |
| `LICENSE` | Required for open source (MIT, Apache-2.0, GPL…) |
| `CONTRIBUTING.md` | How to contribute, branch/commit conventions |
| `CODEOWNERS` | Automatic reviewers (Module 09) |
| `SECURITY.md` | How to report vulnerabilities |
| `.github/pull_request_template.md` | PR checklist |
| `.github/workflows/` | CI/CD (Module 14) |
| `.github/dependabot.yml` | Dependency updates |
| `.pre-commit-config.yaml` | Local checks (Module 13) |
| `CHANGELOG.md` | What changed in each version |

Plus repo settings: branch ruleset on `main`, delete branches automatically after merge (**Settings → General → Automatically delete head branches**), secret scanning and push protection on.

---

## 15.4 Security best practices

1. **Enable 2FA** on your account (required to contribute on GitHub anyway).
2. **Use SSH keys with passphrases** or short-lived fine-grained tokens. Never classic tokens with all scopes and no expiry.
3. **Sign commits** (Module 13).
4. **Turn on secret scanning + push protection:** GitHub blocks pushes that contain known token formats (AWS keys, GitHub tokens, Slack tokens…). It's free for public repos.
5. **Run gitleaks** in pre-commit and CI.
6. **Least privilege:** give collaborators the lowest role they need (Read, Triage, Write, Maintain, Admin).
7. **Protect `main`** with rulesets.
8. **Review third-party Actions** and pin them (Module 14).
9. **Audit access regularly:** remove ex-team members, old deploy keys and unused tokens.

---

## 15.5 "I pushed a secret!" What now?

Act in this order:

1. **Revoke / rotate the secret immediately.** Assume it's been copied: bots scan GitHub for keys within minutes. Deleting the commit does **not** un-leak it.
2. **Check for misuse:** cloud billing, access logs, audit logs.
3. **Remove it from history** (so it isn't re-discovered later):
   ```bash
   git clone --mirror git@github.com:me/repo.git
   cd repo.git
   git filter-repo --invert-paths --path config/secrets.env
   # or replace the value everywhere:
   #   echo 'AKIAXXXXXXXX==>REMOVED' > replacements.txt
   #   git filter-repo --replace-text replacements.txt
   git push --force --mirror
   ```
4. **Tell collaborators to re-clone** (their copies still contain it).
5. If the repo is public or has forks, contact **GitHub Support** to purge cached views and PR references.
6. **Prevent repeats:** add the file to `.gitignore`, add gitleaks/pre-commit, enable push protection, and move to a secrets manager (GitHub secrets, Vault, AWS Secrets Manager, Azure Key Vault).

---

## 15.6 Working on servers (DevOps scenarios)

### Deploying with Git pull on a Linux server

```bash
# One-time: generate a key on the server and add it as a read-only Deploy Key (Module 06)
sudo -u deploy ssh-keygen -t ed25519 -C "deploy@web01" -f /home/deploy/.ssh/id_ed25519 -N ""
sudo -u deploy git clone git@github.com:org/site.git /var/www/site

# Each deploy:
cd /var/www/site
git fetch --all --tags
git checkout --force v1.4.2         # deploy a specific tag, not "whatever is on main"
```

💡 Better long-term: let CI build an artifact or container image and deploy that, instead of `git pull` on production servers.

### Useful settings for servers and CI

```bash
git config --global --add safe.directory /var/www/site   # fixes "detected dubious ownership" errors
git config --global core.sshCommand "ssh -i ~/.ssh/deploy_key -o IdentitiesOnly=yes"
GIT_TERMINAL_PROMPT=0 git pull     # fail instead of waiting for a password prompt
```

### Infrastructure as Code in Git (GitOps)

- Keep Terraform/Ansible/Kubernetes manifests in Git, reviewed through PRs like application code.
- `terraform plan` runs in CI on PRs and is posted as a comment; `apply` runs after merge with approval.
- GitOps tools (**Argo CD**, **Flux**) watch a Git repo and make the cluster match it. **Rollback = `git revert`.**

---

## 15.7 Monorepo vs polyrepo

| | Monorepo (one repo, many projects) | Polyrepo (one repo per project) |
|---|---|---|
| ✅ | Atomic changes across projects, shared tooling, one place to search | Clear ownership, simple CI, smaller clones |
| ⚠️ | Needs path-filtered CI, sparse-checkout, CODEOWNERS at scale | Cross-repo changes need many PRs; version drift |

Helpful Git features for big repos: `git clone --filter=blob:none`, `git sparse-checkout`, `git maintenance start`, `git worktree`.

---

## 15.8 Habits of a Git expert

- `git status` and `git diff --staged` before every commit.
- Pull/rebase from `main` daily; keep branches alive for days, not weeks.
- Small PRs with clear descriptions; review others' PRs promptly.
- Never force-push shared branches; use `--force-with-lease` on your own.
- Tag every release; automate changelogs.
- Know your safety nets: `reflog`, `revert`, `stash`, backups (GitHub is not a backup of last resort; mirror critical repos).
- Automate checks (pre-commit, CI) so humans review logic, not formatting.

---

## ✅ Checkpoint: You can now…

- [ ] Compare GitHub Flow, Trunk-Based and Git Flow and pick one for a team
- [ ] Write Conventional Commit messages
- [ ] Set up a professional repository with all standard files and settings
- [ ] Respond correctly to a leaked secret, in the right order
- [ ] Deploy safely from Git on a server and explain GitOps

## 🧪 Practice

1. Write the `CONTRIBUTING.md` for your `git-practice` repo describing GitHub Flow and Conventional Commits.
2. Add `SECURITY.md`, a PR template and CODEOWNERS.
3. Turn on secret scanning and push protection. Then install gitleaks, put a fake key like `AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY` in a file and run `gitleaks detect` (or `gitleaks git` on newer versions) to see it flagged. Delete the file afterwards.
4. Rewrite your last 5 commit messages in Conventional Commits format using `git rebase -i` (on a practice branch).

---

[⬅ Previous: GitHub Actions](14-github-actions-cicd.md) | [Course home](README.md) | [Next: Troubleshooting & Cheat Sheet ➡](16-troubleshooting-and-cheatsheet.md)
