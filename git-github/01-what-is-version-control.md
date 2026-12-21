# Module 01: What Is Version Control?

[⬅ Course home](README.md) | [Next: Installing Git ➡](02-installing-git.md)

**Level:** Beginner · **Time:** 30 minutes · **Hands-on:** none yet (pure theory, but important)

---

## 1.1 The problem Git solves

Have you ever had a folder like this?

```
report.docx
report_final.docx
report_final_v2.docx
report_final_v2_REALLY_FINAL.docx
report_final_v2_REALLY_FINAL_fixed_by_rahim.docx
```

That is "version control" done by hand. It has problems:

- You don't know **what changed** between two files.
- You don't know **who** changed it or **why**.
- If two people edit at the same time, someone's work gets lost.
- Going back to "the version from last Tuesday" is guesswork.

A **version control system (VCS)** solves this. It records every change to a folder as a **snapshot**, with a note saying who made it, when, and why. You can jump to any snapshot, compare any two, and many people can work on the same files without overwriting each other.

**Git** is the most popular version control system in the world. Almost every software company, open-source project and DevOps team uses it. It is also great for non-code work: documentation, configuration files, notes, infrastructure scripts, even books.

---

## 1.2 Git vs GitHub vs Gist (people mix these up all the time)

| | What it is | Where it lives | Analogy |
|---|---|---|---|
| **Git** | A free program that tracks changes in a folder | On **your computer** | A camera that takes snapshots of your work |
| **GitHub** | A website/company (owned by Microsoft) that stores Git repositories online and adds teamwork features | On the **internet** (github.com) | An online photo album where you and your team share the snapshots |
| **Gist** | A small feature of GitHub for sharing single files or snippets | gist.github.com | A sticky note you can share with a link |

Key points:

- **Git works without GitHub.** You can use Git completely offline, forever.
- **GitHub needs Git.** GitHub is just a place to send (push) your Git history to.
- There are GitHub alternatives that also host Git repos: **GitLab**, **Bitbucket**, **Azure DevOps**, **Gitea**. Everything you learn about Git works with all of them.

---

## 1.3 The vocabulary (learn these 10 words and you understand Git)

| Word | Plain-English meaning |
|---|---|
| **Repository (repo)** | A project folder that Git is watching. It contains your files plus a hidden `.git` folder where the history is stored. |
| **Commit** | One saved snapshot of your project, with a message like "Fix login button". Think of it as a save point in a video game. |
| **Working directory** | The files you see and edit in the folder right now. |
| **Staging area (index)** | A "loading dock" where you place the changes you want in your next commit. |
| **Branch** | A separate line of work. You can try an idea on a branch without disturbing the main version. |
| **Merge** | Combining the work from one branch into another. |
| **Remote** | A copy of the repository somewhere else, usually on GitHub. Its default nickname is `origin`. |
| **Push** | Send your commits **up** to the remote. |
| **Pull** | Bring other people's commits **down** from the remote into your copy. |
| **Clone** | Download a full copy of a remote repository (with all its history) to your computer. |

---

## 1.4 The three areas: the single most important picture in Git

Every file change travels through three places:

```
   ┌──────────────────┐   git add    ┌──────────────────┐  git commit  ┌──────────────────┐
   │ Working directory │ ───────────▶ │  Staging area    │ ───────────▶ │   Repository     │
   │ (files you edit)  │              │ (next snapshot)  │              │ (saved history)  │
   └──────────────────┘              └──────────────────┘              └──────────────────┘
                                                                                │ git push
                                                                                ▼
                                                                       ┌──────────────────┐
                                                                       │ Remote (GitHub)  │
                                                                       └──────────────────┘
```

**Analogy: posting a parcel.**

1. **Working directory** = items lying around your room. You can change them freely.
2. **Staging area** = the box. You choose which items go in the box (`git add`).
3. **Commit** = you seal the box and write a label on it (`git commit -m "label"`). It's now a permanent record.
4. **Push** = you hand the sealed box to the courier, who delivers it to the shared warehouse (GitHub).

Why the extra "box" step? Because it lets you commit **only some** of your changes. You may have edited 5 files but only 2 are ready. Stage those 2, commit them, and keep working on the rest.

---

## 1.5 How Git stores history (a little theory that pays off later)

- Git stores **snapshots**, not differences. Each commit is a full picture of every tracked file at that moment. (Git is clever: unchanged files are not copied again, it just points to the existing version.)
- Every commit gets a unique ID called a **hash**, like `a1b2c3d4e5...` (40 characters; usually you only need the first 7).
- Each commit points to its **parent** (the commit before it). So history is a chain:

```
A ◀── B ◀── C ◀── D   (main)
```

- A **branch** is just a movable label pointing at a commit. Creating a branch is instant and free.
- **HEAD** is a special label meaning "where you are right now" (usually the tip of your current branch).

```
A ◀── B ◀── C ◀── D   ◀ main ◀ HEAD
             ▲
             └── E ◀── F   ◀ feature-login
```

Don't worry if this feels abstract. It will click in Module 08.

---

## 1.6 Distributed: why that matters

Git is **distributed**. That means every clone is a **full copy** of the whole history, not just the latest files.

- You can commit, browse history and create branches **offline**.
- If GitHub went down, every developer still has the full history.
- Most operations are **fast** because they happen on your own disk.

Older systems (SVN, CVS) were **centralized**: one server held the history and you needed a connection to do almost anything.

---

## 1.7 Where Git fits in DevOps

In a modern DevOps team, Git is the **single source of truth**:

- **Application code** lives in Git.
- **Infrastructure as Code** (Terraform, Ansible, Kubernetes YAML) lives in Git.
- **CI/CD pipelines** (GitHub Actions, Jenkins, GitLab CI) start automatically when someone pushes to Git.
- **GitOps** tools (Argo CD, Flux) deploy whatever is in a Git branch to production.

So learning Git well is not optional for anyone in tech. It's the foundation.

---

## ✅ Checkpoint: You can now…

- [ ] Explain the difference between Git, GitHub and Gist
- [ ] Define repository, commit, branch, remote, push, pull and clone
- [ ] Draw the three areas (working directory → staging → repository) and the push to the remote
- [ ] Explain why Git is called "distributed"

## 🧪 Practice (no computer needed)

1. Write in your own words, on paper, what `git add`, `git commit` and `git push` each do using the parcel analogy.
2. Think of one non-code thing in your life you would like to track with version control (notes, CV, configs).

---

[⬅ Course home](README.md) | [Next: Installing Git ➡](02-installing-git.md)
