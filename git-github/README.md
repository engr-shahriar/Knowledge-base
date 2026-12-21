# Git, GitHub ও Gist: শূন্য থেকে Expert

> ২০ বছর ধরে প্রতিদিন Git ব্যবহার করা একজন senior DevOps engineer-এর দৃষ্টিভঙ্গি থেকে লেখা ধাপে ধাপে একটি course।
> শুরু করার জন্য Git, programming বা command line সম্পর্কে আপনার কিছুই জানার দরকার **নেই**। Module গুলো ক্রমানুসারে পড়ুন, প্রতিটি command নিজে টাইপ করুন, আর শেষে আপনি professional-দের মতোই Git ও GitHub ব্যবহার করতে পারবেন।

---

## এই course কীভাবে ব্যবহার করবেন

1. **ক্রমানুসারে এগোন।** প্রতিটি module আগেরটার উপর ভিত্তি করে তৈরি।
2. **Copy-paste না করে টাইপ করুন** (অন্তত প্রথমবার)। চোখের চেয়ে আঙুল দ্রুত শেখে।
3. **প্রতিটি module-এর শেষে "Practice" অংশটি করুন।** এতে ১০–২০ মিনিট লাগে, আর আসল শেখা এখানেই হয়।
4. **Checkpoint ব্যবহার করুন।** প্রতিটি module শেষ হয় "এখন আপনি পারবেন…" তালিকা দিয়ে। সেগুলো না পারলে পরের module-এ যাওয়ার আগে আবার পড়ুন।
5. কাজ করার সময় **cheat sheet খোলা রাখুন** ([Module 16](16-troubleshooting-and-cheatsheet.md))।

### এই course-এ ব্যবহৃত চিহ্নগুলো

| আপনি দেখবেন | এর মানে |
|---|---|
| `git status` | Terminal-এ টাইপ করে **Enter** চাপার মতো একটি command |
| লাইনের শুরুতে `$` | Linux/macOS terminal-এর prompt। **`$` টাইপ করবেন না।** |
| লাইনের শুরুতে `PS>` | Windows PowerShell-এর prompt। **`PS>` টাইপ করবেন না।** |
| `<your-name>` | একটি placeholder। **`< >` সহ** পুরোটা নিজের মান দিয়ে বদলে দিন |
| 💡 | অভিজ্ঞতা থেকে পাওয়া একটি টিপস |
| ⚠️ | সতর্কতা: command চালানোর আগে পড়ুন |
| 🧪 | হাতে-কলমে অনুশীলন |

---

## Roadmap (শেখার পথ)

### Level 1: Beginner (কিছুই না জানা → নিজের কম্পিউটারে Git ব্যবহার)

| # | Module | যা শিখবেন |
|---|---|---|
| 01 | [Version Control কী?](01-what-is-version-control.md) | Git কেন আছে, Git vs GitHub vs Gist, মূল ধারণাগুলো সহজ ভাষায় |
| 02 | [Git Install করা](02-installing-git.md) | Windows, Linux ও macOS-এ install; terminal খোলা; কাজ করছে কিনা যাচাই |
| 03 | [প্রথমবারের Configuration](03-first-time-configuration.md) | Global user set, দেখা, বদলানো ও **remove** করা; config level; editor; line ending |
| 04 | [আপনার প্রথম Repository](04-your-first-repository.md) | `init`, `status`, `add`, `commit`, `log`, `diff`: প্রতিদিনের loop |
| 05 | [.gitignore দিয়ে File Ignore করা](05-gitignore.md) | `.gitignore` rule লেখা, global ignore, ভুল করে commit করা file-এর tracking বন্ধ করা |

### Level 2: Intermediate (GitHub ও অন্যদের সাথে কাজ)

| # | Module | যা শিখবেন |
|---|---|---|
| 06 | [GitHub Account ও Authentication](06-github-account-and-authentication.md) | Account খোলা, Linux ও Windows-এ SSH key ও HTTPS token, `gh` CLI login |
| 07 | [Remote: Push, Pull ও Clone](07-remotes-push-pull-clone.md) | Local repo-কে GitHub-এ যুক্ত করা, push, pull, fetch, clone, remote পরিচালনা |
| 08 | [Branching ও Merging](08-branching-and-merging.md) | Branch, merge, merge conflict এবং শান্তভাবে সেগুলো সমাধান |
| 09 | [GitHub-এ একসাথে কাজ](09-collaborating-on-github.md) | Pull request, fork, issue, code review, branch protection |
| 10 | [নিরাপদে Undo করা](10-undoing-changes.md) | `restore`, `reset`, `revert`, `amend`, `stash`, `reflog`: আপনার safety net |
| 11 | [GitHub Desktop ও VS Code (GUI tool)](11-github-desktop-and-vscode.md) | Command ছাড়া click করে সব কাজ |
| 12 | [GitHub Gist](12-github-gist.md) | Web, CLI ও Git থেকে Gist তৈরি, edit, clone ও share |

### Level 3: Expert (DevOps মানের Git)

| # | Module | যা শিখবেন |
|---|---|---|
| 13 | [Advanced Git](13-advanced-git.md) | Interactive rebase, cherry-pick, bisect, tag, worktree, submodule, hook, LFS, signed commit |
| 14 | [GitHub Actions (CI/CD)](14-github-actions-cicd.md) | Workflow, secret ও environment দিয়ে test ও deployment automate করা |
| 15 | [Professional Workflow ও Best Practice](15-workflows-and-best-practices.md) | Branching strategy, commit convention, security, leak হওয়া secret, repo-র পরিচ্ছন্নতা |
| 16 | [Troubleshooting ও Cheat Sheet](16-troubleshooting-and-cheatsheet.md) | সবচেয়ে সাধারণ ২৫টি error-এর সমাধান; এক পাতার command reference |

### Level 4: GitHub-এর প্রতিটি Feature বিস্তারিত

| # | Module | যা শিখবেন |
|---|---|---|
| 17 | [GitHub Repository Tour](17-github-repository-tour.md) | প্রতিটি tab (Code, Issues, PR, Agents, Actions, Projects, Wiki, Security, Insights, Settings) কী ও কীভাবে ব্যবহার; Code tab বিস্তারিত |
| 18 | [Issues ও Projects](18-issues-and-projects.md) | Issue-এর পূর্ণ জীবনচক্র, label, milestone, template; GitHub Projects board, field, iteration, automation |
| 19 | [Wiki, Discussions ও Pages](19-wiki-discussions-pages.md) | Wiki page ও wiki repo, community forum, GitHub Pages দিয়ে free website ও custom domain |
| 20 | [Packages ও Releases](20-packages-and-releases.md) | Package কী, GitHub Packages (ghcr.io, npm), token, release notes ও asset সহ Release |
| 21 | [Copilot ও Agents](21-copilot-and-agents.md) | Copilot-এর সব রূপ, AI agent কীভাবে কাজ করে, issue assign করে PR পাওয়া, agent customization |
| 22 | [Security, Insights ও Codespaces](22-security-insights-codespaces.md) | Dependabot, secret scanning, CodeQL, SECURITY.md; Insights-এর পরিসংখ্যান; cloud-এ Codespaces ও devcontainer |

---

## যা যা লাগবে

- **Windows 10/11**, **Linux** (Ubuntu, Debian, Fedora ইত্যাদি) বা **macOS** সহ একটি কম্পিউটার
- Internet সংযোগ
- সব exercise করলে মোট প্রায় **২০–৩০ ঘণ্টা** (প্রতি module-এ মোটামুটি ১–২ ঘণ্টা)

প্রস্তুত? শুরু করুন **[Module 01: Version Control কী?](01-what-is-version-control.md)** দিয়ে
