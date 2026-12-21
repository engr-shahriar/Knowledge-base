# Module 09: Collaborating on GitHub (Pull Requests, Forks, Issues, Reviews)

[⬅ Previous: Branching & Merging](08-branching-and-merging.md) | [Course home](README.md) | [Next: Undoing Things Safely ➡](10-undoing-changes.md)

**Level:** Intermediate · **Time:** 1.5 hours · **Hands-on:** yes

---

## 9.1 The tour of a GitHub repository page

| Tab | What's there |
|---|---|
| **Code** | Files, branches, the README, the green **Code** button (clone URLs) |
| **Issues** | Bug reports, feature requests, to-do items |
| **Pull requests** | Proposed changes waiting for review and merge |
| **Actions** | CI/CD workflow runs (Module 14) |
| **Projects** | Kanban boards and tables for planning |
| **Wiki** | Optional long-form docs |
| **Security** | Dependabot alerts, secret scanning, code scanning |
| **Insights** | Contributors, traffic, commit activity |
| **Settings** | (Admins) collaborators, branches, rules, secrets, webhooks |

💡 Press **`.`** (full stop) on any repo page to open it in **github.dev**, a VS Code editor in your browser. Press **`t`** to search files.

---

## 9.2 Two ways to collaborate

| Model | Who | How |
|---|---|---|
| **Shared repository** | Teams and companies | Everyone is a collaborator, pushes **branches** to the same repo, opens PRs |
| **Fork & pull** | Open source, outsiders | You can't push to their repo, so you **fork** (copy) it to your account, push there, then open a PR back |

### Add collaborators (shared model)

Repo → **Settings → Collaborators** (personal repos) or **Collaborators and teams** (organisation repos) → **Add people**. They get an email invitation.

---

## 9.3 Pull Requests (PRs): the heart of GitHub

A **pull request** says: *"I've made changes on branch X. Please review them and merge them into main."* It shows the diff, lets people comment line by line, runs automated checks, and records the discussion forever.

### Full PR workflow (shared repo)

```bash
# 1. Start fresh
git switch main
git pull

# 2. Branch
git switch -c feature/add-contact-page

# 3. Work and commit
echo "Contact: hello@example.com" > contact.md
git add contact.md
git commit -m "Add contact page"

# 4. Push the branch
git push -u origin feature/add-contact-page
```

Git prints a link: `Create a pull request for 'feature/add-contact-page' on GitHub by visiting: https://github.com/...`

```bash
# 5a. Open the PR from the terminal
gh pr create --title "Add contact page" --body "Adds a contact page with support email." --base main

# 5b. ...or open the link / click the yellow "Compare & pull request" banner on GitHub
```

### Writing a good PR

- **Title:** what it does, like a commit summary.
- **Description:** *why* it's needed, *what* changed, *how to test*, screenshots for UI changes.
- **Link issues:** write `Closes #12` or `Fixes #12` and the issue closes automatically when the PR merges.
- **Keep it small.** Under ~400 changed lines gets real review. 3,000 lines gets "LGTM" without reading.
- Use **Draft PR** (`gh pr create --draft`) to share early work that isn't ready.

### Reviewing a PR

On the PR → **Files changed** tab:

- Click the **+** next to a line to comment.
- Use **"Add a suggestion"** (±icon) to propose an exact code change the author can apply with one click.
- Finish with **Review changes** → **Comment**, **Approve** or **Request changes**.

From the CLI:

```bash
gh pr list                     # open PRs
gh pr checkout 42              # check out PR #42 locally to test it
gh pr diff 42
gh pr review 42 --approve
gh pr review 42 --request-changes --body "Please add tests"
```

### Updating a PR after feedback

Just commit and push to the **same branch**. The PR updates automatically:

```bash
git commit -am "Address review: validate email format"
git push
```

### Merging a PR: the three buttons

| Button | Result | When to use |
|---|---|---|
| **Create a merge commit** | All commits + a merge commit | You want full history of every commit |
| **Squash and merge** | All PR commits become **one** commit on main | Most popular; keeps main clean |
| **Rebase and merge** | PR commits replayed onto main, no merge commit | Linear history with individual commits |

```bash
gh pr merge 42 --squash --delete-branch
```

After merging, clean up locally:

```bash
git switch main
git pull
git branch -d feature/add-contact-page
```

---

## 9.4 Fork & Pull workflow (contributing to someone else's project)

```bash
# 1. Fork on GitHub (Fork button, top right) or:
gh repo fork <owner>/<repo> --clone
cd <repo>

# If you forked on the website, clone YOUR fork:
git clone git@github.com:<you>/<repo>.git
cd <repo>

# 2. Add the original as "upstream"
git remote add upstream https://github.com/<owner>/<repo>.git
git remote -v
#   origin    → your fork (you can push)
#   upstream  → original (read-only for you)

# 3. Branch, work, commit, push to YOUR fork
git switch -c fix/typo-in-docs
# ...edit...
git commit -am "Fix typo in installation docs"
git push -u origin fix/typo-in-docs

# 4. Open PR from your fork's branch to upstream main
gh pr create --repo <owner>/<repo>
```

### Keep your fork up to date

```bash
git switch main
git fetch upstream
git rebase upstream/main        # or: git merge upstream/main
git push origin main
```

Or click **Sync fork** on your fork's GitHub page, or `gh repo sync`.

💡 Before contributing to open source, read the project's `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md`. Look for issues labelled **good first issue**.

---

## 9.5 Issues

Issues track bugs, ideas and tasks.

- Use **labels** (`bug`, `enhancement`, `documentation`), **assignees**, and **milestones**.
- Reference issues anywhere with `#123`; reference commits by hash; mention people with `@username`.
- Closing keywords in a PR description or commit message: `close`, `closes`, `closed`, `fix`, `fixes`, `fixed`, `resolve`, `resolves`, `resolved` + `#number`.
- **Issue templates** (`.github/ISSUE_TEMPLATE/`) give reporters a form to fill in.

```bash
gh issue create --title "Login button broken on mobile" --label bug
gh issue list --assignee @me
gh issue close 12
```

---

## 9.6 Protecting the main branch (team settings)

Stop anyone (including you at 2 a.m.) from pushing broken code straight to `main`:

Repo → **Settings → Rules → Rulesets → New branch ruleset** (or the older **Settings → Branches → Branch protection rules**). Target `main` and enable:

- ✅ **Require a pull request before merging** (with 1+ approvals)
- ✅ **Require status checks to pass** (your CI tests from Module 14)
- ✅ **Require conversation resolution before merging**
- ✅ **Block force pushes**
- ✅ **Restrict deletions**
- Optional: **Require linear history**, **Require signed commits**

💡 On a **free personal account**, rulesets and branch protection are enforced on **public** repos. For **private** repos they need a paid plan (Pro, Team or Enterprise). If you're practising on a private repo, make a public test repo for this step.

### CODEOWNERS: automatic reviewers

Create `.github/CODEOWNERS`:

```
# Everything: platform team reviews
*                     @my-org/platform-team

# Terraform: infra team
/terraform/           @my-org/infra-team

# CI workflows: DevOps lead
/.github/workflows/   @devops-lead
```

With "Require review from Code Owners" enabled, PRs touching those paths need their approval.

### PR template

`.github/pull_request_template.md` pre-fills every new PR:

```markdown
## What
## Why
## How to test
## Checklist
- [ ] Tests added/updated
- [ ] Docs updated
```

---

## 9.7 Other GitHub features worth knowing

| Feature | Use |
|---|---|
| **Releases** | Package a tagged version with notes and downloadable files (`gh release create v1.0.0`) |
| **GitHub Pages** | Free static website hosting from a repo (Settings → Pages) |
| **Discussions** | Forum-style Q&A for a project |
| **Projects** | Kanban/table planning linked to issues and PRs |
| **Dependabot** | Automatic PRs to update vulnerable dependencies (Settings → Code security) |
| **Codespaces** | A full cloud dev environment in the browser |
| **Templates** | Mark a repo as a template so others can start new repos from it |
| **Organizations** | Shared accounts for companies/teams with fine-grained permissions |

---

## ✅ Checkpoint: You can now…

- [ ] Open, review, update and merge a pull request (web and `gh`)
- [ ] Choose between merge, squash and rebase merges
- [ ] Fork a project, keep it in sync with `upstream`, and contribute back
- [ ] Use issues with labels and closing keywords
- [ ] Protect `main` with rules and set up CODEOWNERS

## 🧪 Practice

1. In your `git-practice` repo, create an issue "Add contact page".
2. Branch, commit, push, and open a PR whose description says `Closes #1`.
3. Review your own PR: leave a comment and a suggestion. Apply the suggestion.
4. Squash-merge it and watch the issue close automatically.
5. Add a branch ruleset requiring a PR for `main`, then try `git push` directly to main and see it rejected.
6. Fork any public repo (e.g. a "first-contributions" practice repo), add `upstream`, and sync it.

---

[⬅ Previous: Branching & Merging](08-branching-and-merging.md) | [Course home](README.md) | [Next: Undoing Things Safely ➡](10-undoing-changes.md)
