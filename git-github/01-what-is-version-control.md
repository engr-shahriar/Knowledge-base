# Module 01: Version Control কী?

[⬅ Course home](README.md) | [পরবর্তী: Git Install করা ➡](02-installing-git.md)

**Level:** Beginner · **সময়:** ৩০ মিনিট · **Hands-on:** এখনো নেই (শুধু theory, কিন্তু গুরুত্বপূর্ণ)

---

## 1.1 Git যে সমস্যার সমাধান করে

আপনার কি কখনো এমন একটি folder ছিল?

```
report.docx
report_final.docx
report_final_v2.docx
report_final_v2_REALLY_FINAL.docx
report_final_v2_REALLY_FINAL_fixed_by_rahim.docx
```

এটাই হাতে-কলমে করা "version control"। এর সমস্যাগুলো হলো:

- দুটি file-এর মধ্যে **কী বদলেছে** তা আপনি জানেন না।
- **কে** বদলেছে বা **কেন** বদলেছে তা জানেন না।
- দুজন একসাথে edit করলে একজনের কাজ হারিয়ে যায়।
- "গত মঙ্গলবারের version"-এ ফিরে যাওয়া মানে অনুমান করা।

একটি **version control system (VCS)** এই সমস্যার সমাধান করে। এটি একটি folder-এর প্রতিটি পরিবর্তনকে একটি **snapshot** হিসেবে রেকর্ড করে, সাথে একটি note থাকে যে কে, কখন এবং কেন পরিবর্তনটি করেছে। আপনি যেকোনো snapshot-এ যেতে পারেন, যেকোনো দুটি তুলনা করতে পারেন, আর অনেক মানুষ একে অপরের কাজ মুছে না দিয়ে একই file-এ কাজ করতে পারে।

**Git** হলো বিশ্বের সবচেয়ে জনপ্রিয় version control system। প্রায় সব software company, open-source project ও DevOps team এটি ব্যবহার করে। Code ছাড়া অন্য কাজেও এটি দারুণ: documentation, configuration file, note, infrastructure script, এমনকি বই লেখাতেও।

---

## 1.2 Git vs GitHub vs Gist (মানুষ সবসময় এগুলো গুলিয়ে ফেলে)

| | এটি কী | কোথায় থাকে | উপমা |
|---|---|---|---|
| **Git** | একটি free program যা একটি folder-এর পরিবর্তন track করে | **আপনার কম্পিউটারে** | একটি ক্যামেরা যা আপনার কাজের snapshot তোলে |
| **GitHub** | একটি website/company (Microsoft-এর মালিকানাধীন) যা Git repository online-এ রাখে এবং teamwork-এর সুবিধা যোগ করে | **Internet-এ** (github.com) | একটি online photo album যেখানে আপনি ও আপনার team snapshot share করেন |
| **Gist** | GitHub-এর একটি ছোট feature, একটি file বা snippet share করার জন্য | gist.github.com | একটি sticky note যা link দিয়ে share করা যায় |

মূল কথা:

- **Git, GitHub ছাড়াই চলে।** আপনি চিরকাল পুরোপুরি offline-এ Git ব্যবহার করতে পারেন।
- **GitHub-এর Git লাগে।** GitHub শুধু একটি জায়গা যেখানে আপনি আপনার Git history পাঠান (push করেন)।
- Git repo host করার জন্য GitHub-এর বিকল্পও আছে: **GitLab**, **Bitbucket**, **Azure DevOps**, **Gitea**। Git সম্পর্কে যা শিখবেন তা এগুলোর সবগুলোতেই কাজ করে।

---

## 1.3 শব্দভাণ্ডার (এই ১০টি শব্দ শিখলেই Git বুঝবেন)

| শব্দ | সহজ বাংলায় মানে |
|---|---|
| **Repository (repo)** | একটি project folder যেটি Git নজরে রাখছে। এতে আপনার file গুলো এবং একটি লুকানো `.git` folder থাকে যেখানে history জমা থাকে। |
| **Commit** | আপনার project-এর একটি saved snapshot, সাথে "Fix login button"-এর মতো একটি message। এটিকে video game-এর save point হিসেবে ভাবুন। |
| **Working directory** | এই মুহূর্তে folder-এ আপনি যে file গুলো দেখছেন ও edit করছেন। |
| **Staging area (index)** | একটি "loading dock" যেখানে আপনি পরের commit-এ যে পরিবর্তনগুলো রাখতে চান তা সাজিয়ে রাখেন। |
| **Branch** | কাজের একটি আলাদা ধারা। মূল version-কে বিরক্ত না করে একটি branch-এ নতুন idea চেষ্টা করতে পারেন। |
| **Merge** | এক branch-এর কাজ আরেকটিতে মিলিয়ে দেওয়া। |
| **Remote** | Repository-র একটি copy যা অন্য কোথাও থাকে, সাধারণত GitHub-এ। এর default ডাকনাম হলো `origin`। |
| **Push** | আপনার commit গুলো remote-এ **উপরে** পাঠানো। |
| **Pull** | অন্যদের commit গুলো remote থেকে **নিচে** আপনার copy-তে আনা। |
| **Clone** | একটি remote repository-র পুরো copy (সব history সহ) আপনার কম্পিউটারে download করা। |

---

## 1.4 তিনটি এলাকা: Git-এর সবচেয়ে গুরুত্বপূর্ণ ছবি

প্রতিটি file পরিবর্তন তিনটি জায়গা দিয়ে যায়:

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

**উপমা: একটি পার্সেল পাঠানো।**

1. **Working directory** = আপনার ঘরে ছড়িয়ে থাকা জিনিসপত্র। যখন খুশি বদলাতে পারেন।
2. **Staging area** = বাক্স। কোন জিনিস বাক্সে যাবে তা আপনি বাছাই করেন (`git add`)।
3. **Commit** = বাক্স সিল করে তার উপর একটি লেবেল লেখা (`git commit -m "label"`)। এখন এটি একটি স্থায়ী রেকর্ড।
4. **Push** = সিল করা বাক্স কুরিয়ারের হাতে দেওয়া, যে এটি shared গুদামে (GitHub) পৌঁছে দেয়।

এই বাড়তি "বাক্স" ধাপ কেন? কারণ এতে আপনি আপনার পরিবর্তনের **শুধু কিছু অংশ** commit করতে পারেন। হয়তো ৫টি file edit করেছেন কিন্তু ২টি তৈরি। ওই ২টি stage করে commit করুন, বাকিগুলোতে কাজ চালিয়ে যান।

---

## 1.5 Git কীভাবে history জমা রাখে (একটু theory যা পরে কাজে লাগবে)

- Git পার্থক্য নয়, **snapshot** জমা রাখে। প্রতিটি commit হলো ওই মুহূর্তে track করা প্রতিটি file-এর পূর্ণ ছবি। (Git বুদ্ধিমান: অপরিবর্তিত file আবার copy করে না, শুধু আগের version-এর দিকে নির্দেশ করে।)
- প্রতিটি commit একটি অনন্য ID পায় যাকে **hash** বলে, যেমন `a1b2c3d4e5...` (৪০ অক্ষর; সাধারণত প্রথম ৭টিই যথেষ্ট)।
- প্রতিটি commit তার **parent**-এর দিকে নির্দেশ করে (আগের commit)। তাই history একটি শিকলের মতো:

```
A ◀── B ◀── C ◀── D   (main)
```

- একটি **branch** হলো একটি commit-এর দিকে নির্দেশ করা একটি সরানো যায় এমন লেবেল মাত্র। Branch তৈরি করা তাৎক্ষণিক ও খরচহীন।
- **HEAD** একটি বিশেষ লেবেল যার মানে "আপনি এখন কোথায় আছেন" (সাধারণত আপনার current branch-এর মাথা)।

```
A ◀── B ◀── C ◀── D   ◀ main ◀ HEAD
             ▲
             └── E ◀── F   ◀ feature-login
```

এটা বিমূর্ত লাগলে চিন্তা করবেন না। Module 08-এ এটি পরিষ্কার হয়ে যাবে।

---

## 1.6 Distributed: এটি কেন গুরুত্বপূর্ণ

Git হলো **distributed**। মানে প্রতিটি clone পুরো history-র একটি **পূর্ণ copy**, শুধু সর্বশেষ file নয়।

- আপনি **offline**-এ commit করতে, history দেখতে ও branch তৈরি করতে পারেন।
- GitHub বন্ধ হয়ে গেলেও প্রত্যেক developer-এর কাছে পুরো history থাকে।
- বেশিরভাগ কাজ **দ্রুত** হয় কারণ সেগুলো আপনার নিজের disk-এ ঘটে।

পুরনো system (SVN, CVS) ছিল **centralized**: একটি server-এ history থাকত এবং প্রায় যেকোনো কাজের জন্য connection লাগত।

---

## 1.7 DevOps-এ Git-এর জায়গা

একটি আধুনিক DevOps team-এ Git হলো **single source of truth** (সত্যের একমাত্র উৎস):

- **Application code** থাকে Git-এ।
- **Infrastructure as Code** (Terraform, Ansible, Kubernetes YAML) থাকে Git-এ।
- কেউ Git-এ push করলে **CI/CD pipeline** (GitHub Actions, Jenkins, GitLab CI) স্বয়ংক্রিয়ভাবে শুরু হয়।
- **GitOps** tool (Argo CD, Flux) একটি Git branch-এ যা আছে তা production-এ deploy করে।

তাই tech-এ যে কারো জন্য Git ভালোভাবে শেখা ঐচ্ছিক নয়। এটাই ভিত্তি।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Git, GitHub ও Gist-এর পার্থক্য ব্যাখ্যা করতে
- [ ] Repository, commit, branch, remote, push, pull ও clone-এর সংজ্ঞা দিতে
- [ ] তিনটি এলাকা (working directory → staging → repository) এবং remote-এ push আঁকতে
- [ ] Git-কে কেন "distributed" বলা হয় তা ব্যাখ্যা করতে

## 🧪 Practice (কম্পিউটার লাগবে না)

1. পার্সেলের উপমা ব্যবহার করে `git add`, `git commit` ও `git push` প্রতিটি কী করে তা কাগজে নিজের ভাষায় লিখুন।
2. আপনার জীবনের এমন একটি non-code জিনিসের কথা ভাবুন যা আপনি version control দিয়ে track করতে চান (note, CV, config)।

---

[⬅ Course home](README.md) | [পরবর্তী: Git Install করা ➡](02-installing-git.md)
