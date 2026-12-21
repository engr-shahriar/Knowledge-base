# Module 19: Wiki, Discussions ও GitHub Pages

[⬅ পূর্ববর্তী: Issues ও Projects](18-issues-and-projects.md) | [Course home](README.md) | [পরবর্তী: Packages ও Releases ➡](20-packages-and-releases.md)

**Level:** Intermediate · **সময়:** ১.৫ ঘণ্টা · **Hands-on:** হ্যাঁ

তিনটি tool, তিনটি কাজ: **Wiki** = documentation, **Discussions** = community আলোচনা, **Pages** = free website।

---

## 19.1 Wiki কী?

**Wiki** হলো repo-র সাথে যুক্ত কয়েকটি documentation page-এর একটি ছোট website। README যেখানে "শুরু করার পাতা", Wiki সেখানে বড় manual: installation guide, architecture, FAQ, runbook।

কীভাবে কাজ করে:
- প্রতিটি page একটি Markdown file।
- Wiki আসলে **আলাদা একটি Git repository** (`<repo>.wiki.git`)। তাই এটি clone করে local-এ edit ও push করা যায়।
- Public repo-র wiki সবাই পড়তে পারে; edit করতে পারে collaborator-রা (Settings-এ চাইলে সবাইকে অনুমতি দেওয়া যায়)।
- ⚠️ Free plan-এ **private** repo-তে Wiki পাওয়া যায় না; public repo-তে পাওয়া যায়।

### চালু করুন

Settings → General → Features → ✅ **Wikis**। চাইলে "Restrict editing to users in teams with push access only" tick দিন।

### প্রথম page তৈরি (website)

1. **Wiki** tab → **Create the first page**।
2. Title: `Home` (এটিই wiki-র প্রথম পাতা)।
3. Markdown-এ লিখুন → **Save page**।
4. আরও page: **New page** (যেমন `Installation`, `Troubleshooting`)।

### Wiki-র বিশেষ page

| Page | কাজ |
|---|---|
| `Home` | Wiki-র মূল পাতা |
| `_Sidebar` | প্রতিটি page-এর পাশে দেখানো নিজের তৈরি menu |
| `_Footer` | প্রতিটি page-এর নিচে দেখানো লেখা |

Page-এর মধ্যে link: `[[Installation]]` বা `[[Setup guide|Installation]]` (দেখানো লেখা|page-এর নাম)।

### Command line থেকে Wiki edit

```bash
git clone https://github.com/<owner>/<repo>.wiki.git
cd <repo>.wiki
echo "# Runbook" > Runbook.md
git add Runbook.md
git commit -m "Add runbook page"
git push
```

File-এর নাম = page-এর নাম (`Runbook.md` → "Runbook")। Folder ব্যবহার করা যায় কিন্তু website-এ সব page সমতল তালিকায় দেখায়।

### Wiki না docs/ folder?

| | Wiki | Repo-র `docs/` folder |
|---|---|---|
| পরিবর্তন review (PR) | ❌ সরাসরি save হয় | ✅ PR দিয়ে review |
| Code-এর সাথে version | ❌ আলাদা repo | ✅ একই commit-এ code ও doc |
| সহজে edit | ✅ খুব সহজ | মাঝারি |

💡 DevOps team-এ সাধারণত গুরুত্বপূর্ণ doc `docs/`-এ রাখা হয় (review হয়, version থাকে), আর Wiki ব্যবহার হয় দ্রুত-বদলানো note বা FAQ-এর জন্য।

---

## 19.2 Discussions কী?

**Discussions** হলো repo-র ভেতরে একটি **forum**। Issue যেখানে "করার মতো কাজ", Discussion সেখানে "কথা বলার জায়গা": প্রশ্নোত্তর, idea, ঘোষণা, দেখানো।

| এটি Issue হবে | এটি Discussion হবে |
|---|---|
| "Login button crash করছে" (নির্দিষ্ট bug) | "কোন database ব্যবহার করা উচিত?" |
| "Dark mode যোগ করুন" (সিদ্ধান্ত হওয়া কাজ) | "Dark mode কি দরকার? মতামত দিন" |
| | "v3.0 release হয়েছে!" (ঘোষণা) |

### চালু করুন

Settings → General → Features → ✅ **Discussions** → **Set up discussions** (একটি স্বাগত post তৈরি হয়)।

### Category

Default category: **Announcements** (শুধু maintainer post করতে পারে), **General**, **Ideas**, **Polls**, **Q&A**, **Show and tell**। ✏️ দিয়ে নিজের category তৈরি/বদল করুন।

### ব্যবহার

- **New discussion** → category বেছে title ও লেখা দিন।
- **Q&A** category-তে কোনো উত্তরকে **Mark as answer** করা যায়; প্রশ্নের পাশে ✅ দেখায়, ফলে পরে অন্যরা সহজে খুঁজে পায়।
- **Polls**: ভোট নেওয়া।
- **Upvote** (⬆️): জনপ্রিয় প্রশ্ন/idea উপরে ওঠে।
- একটি issue-কে **Convert to discussion** করা যায়, আবার discussion থেকে **Create issue from discussion**।
- গুরুত্বপূর্ণ discussion **Pin** করুন।
- Discussion template: `.github/DISCUSSION_TEMPLATE/<category>.yml`।

---

## 19.3 GitHub Pages কী?

**GitHub Pages** একটি repo থেকে **free static website** host করে: `https://<username>.github.io` বা `https://<username>.github.io/<repo>`। HTML/CSS/JavaScript বা Markdown থেকে তৈরি site চলে; server-side code (PHP, database) চলে না।

ব্যবহার: personal portfolio, project documentation, blog, এই Knowledge Base-এর মতো tutorial site।

- Public repo-তে free plan-এই চলে (private repo থেকে Pages-এর জন্য paid plan লাগে)।
- HTTPS free; নিজের domain (যেমন `docs.example.com`) যুক্ত করা যায়।
- সীমা: site-এর আকার ~1 GB, মাসে ~100 GB bandwidth (soft limit)। বাণিজ্যিক বড় site-এর জন্য নয়।

### পদ্ধতি ১: Branch থেকে deploy (সবচেয়ে সহজ)

1. Repo-তে `index.html` বা `index.md` রাখুন (root-এ বা `docs/` folder-এ)।
2. Settings → **Pages** → **Build and deployment → Source: Deploy from a branch**।
3. Branch: `main`, Folder: `/ (root)` বা `/docs` → **Save**।
4. ১–২ মিনিট পর উপরে link দেখাবে: `https://<username>.github.io/<repo>/`।

Markdown file থাকলে GitHub **Jekyll** দিয়ে স্বয়ংক্রিয়ভাবে HTML বানায়। Theme বদলাতে `_config.yml`:

```yaml
theme: jekyll-theme-cayman
title: My Knowledge Base
```

### পদ্ধতি ২: GitHub Actions দিয়ে deploy (Hugo, MkDocs, React ইত্যাদির জন্য)

Settings → Pages → Source: **GitHub Actions**। তারপর একটি workflow (MkDocs উদাহরণ):

```yaml
name: Deploy docs
on:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
      - run: pip install mkdocs-material && mkdocs build
      - uses: actions/upload-pages-artifact@v5   # check the latest major version
        with:
          path: site
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v5            # check the latest major version
```

(`build` job site তৈরি করে artifact হিসেবে upload করে; `deploy` job সেটি Pages-এ প্রকাশ করে।)

### Personal site: `<username>.github.io`

`<username>.github.io` নামে একটি repo তৈরি করলে তার site সরাসরি `https://<username>.github.io`-এ চলে (repo-র নাম URL-এ থাকে না)।

### নিজের domain

1. Settings → Pages → **Custom domain** → `docs.example.com` → Save (repo-তে একটি `CNAME` file তৈরি হয়)।
2. আপনার DNS provider-এ: `docs` নামে একটি **CNAME** record → `<username>.github.io`।
3. DNS কাজ করলে ✅ **Enforce HTTPS** tick দিন।
4. নিরাপত্তার জন্য domain-টি **verify** করুন: profile Settings → Pages → Add a domain (অন্য কেউ যাতে আপনার domain দখল করতে না পারে)।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Wiki চালু করে page, sidebar ও link তৈরি করতে, এবং wiki repo clone করে edit করতে
- [ ] কখন Wiki আর কখন `docs/` folder ব্যবহার করবেন তা ঠিক করতে
- [ ] Issue ও Discussion-এর পার্থক্য বুঝে Discussions set up করতে
- [ ] Branch থেকে এবং Actions দিয়ে GitHub Pages site প্রকাশ করতে
- [ ] Pages-এ নিজের domain ও HTTPS যুক্ত করতে

## 🧪 Practice

1. একটি public practice repo-তে Wiki চালু করে `Home`, `Installation` ও `_Sidebar` page তৈরি করুন। তারপর wiki clone করে command line থেকে একটি page যোগ করুন।
2. Discussions চালু করে Q&A-তে একটি প্রশ্ন post করুন এবং নিজের উত্তরকে "Mark as answer" করুন।
3. একটি issue-কে discussion-এ convert করুন।
4. `docs/index.md` লিখে Pages চালু করুন (main, `/docs`) এবং site খুলুন।
5. `<username>.github.io` repo তৈরি করে একটি ছোট personal page প্রকাশ করুন।

---

[⬅ পূর্ববর্তী: Issues ও Projects](18-issues-and-projects.md) | [Course home](README.md) | [পরবর্তী: Packages ও Releases ➡](20-packages-and-releases.md)
