# Module 12: GitHub Gist

[⬅ পূর্ববর্তী: GitHub Desktop ও VS Code](11-github-desktop-and-vscode.md) | [Course home](README.md) | [পরবর্তী: Advanced Git ➡](13-advanced-git.md)

**Level:** Intermediate · **সময়:** ৪৫ মিনিট · **Hands-on:** হ্যাঁ

---

## 12.1 Gist কী?

একটি **Gist** (https://gist.github.com) হলো **এক বা কয়েকটি file** share করার একটি হালকা উপায়: একটি script, একটি config snippet, note, log-এর একটি অংশ। এটিকে "Git-এর ক্ষমতাসম্পন্ন pastebin" হিসেবে ভাবুন।

| | Repository | Gist |
|---|---|---|
| আকার | পুরো project | Snippet, একক script |
| Folder | ✅ হ্যাঁ | ❌ না (file-এর একটি সমতল তালিকা) |
| Issue, PR, Actions | ✅ হ্যাঁ | ❌ না (শুধু comment) |
| Version history | ✅ হ্যাঁ | ✅ হ্যাঁ (প্রতিটি edit একটি Git commit) |
| Git দিয়ে clone/push করা যায় | ✅ হ্যাঁ | ✅ হ্যাঁ |
| Fork, star করা যায় | ✅ হ্যাঁ | ✅ হ্যাঁ |

**DevOps-এর সাধারণ ব্যবহার:** সহকর্মীর সাথে একটি bash one-liner share করা, একটি নমুনা `docker-compose.yml`, bug report-এর জন্য একটি Kubernetes manifest, ব্যক্তিগত "dotfiles" snippet, একটি install script যা অন্যরা `curl` করতে পারে।

### Public vs Secret

| ধরন | কে দেখতে পারে | Search-এ আসে? |
|---|---|---|
| **Public** | সবাই | হ্যাঁ, Discover ও search-এ দেখা যায় |
| **Secret** | **Link আছে** এমন যে কেউ | না |

⚠️ **"Secret" মানে private নয়।** URL পেলে যে কেউ পড়তে পারে। **কোনো Gist-এ কখনো password, token বা key রাখবেন না।** সত্যিকারের private জিনিসের জন্য একটি private repository ব্যবহার করুন।

একটি secret Gist-কে public করা যায়, কিন্তু একটি public Gist-কে আবার secret করা **যায় না** (delete করে আবার তৈরি করতে হবে)।

---

## 12.2 Website-এ একটি Gist তৈরি

1. **https://gist.github.com**-এ যান (logged in অবস্থায়)।
2. **Gist description:** যেমন "Backup script for PostgreSQL"।
3. **Filename including extension:** যেমন `pg_backup.sh`। Extension থেকে syntax highlighting হয় (`.md` সাজানো Markdown হিসেবে দেখায়)।
4. Content paste করুন।
5. একই Gist-এ আরও file চাইলে **Add file**।
6. সবুজ button-এর dropdown-এ click করুন: **Create secret gist** বা **Create public gist**।

### Edit, delete ও history দেখা

- Gist page-এ: **Edit**, **Delete**, **Star**, **Fork**।
- **Revisions** tab প্রতিটি পরিবর্তন diff সহ দেখায়, ঠিক `git log -p`-এর মতো।
- **আপনার gist:** avatar-এ click → **Your gists**, অথবা `https://gist.github.com/<username>`।

---

## 12.3 একটি Gist share ও ব্যবহার করা

প্রতিটি Gist-এর একটি URL থাকে, যেমন `https://gist.github.com/<username>/<gist-id>`।

| চাইলে | কীভাবে |
|---|---|
| Link দিতে | Page-এর URL copy করুন |
| একটি website/blog-এ embed | **Embed** dropdown → `<script src="https://gist.github.com/<user>/<id>.js"></script>` tag copy করুন |
| Raw file (`curl`/`wget`-এর জন্য) | একটি file-এ **Raw** click করুন। URL দেখতে `https://gist.githubusercontent.com/<user>/<id>/raw/<file>`-এর মতো |
| সব download | **Download ZIP** |

```bash
# একটি gist থেকে script download
curl -fsSL https://gist.githubusercontent.com/<user>/<id>/raw/pg_backup.sh -o pg_backup.sh
```

⚠️ একটি Gist থেকে `curl … | bash` চালানো মানে **এই মুহূর্তে** এতে যা আছে তা চালানো। গুরুত্বপূর্ণ কিছুর জন্য একটি নির্দিষ্ট revision-এ pin করুন (একটি revision-এর Raw URL-এ commit hash থাকে) এবং চালানোর আগে script পড়ে নিন।

---

## 12.4 Command line থেকে Gist (GitHub CLI)

আপনি Module 06-এ `gh auth login` দিয়ে log in করেছেন। এখন:

```bash
# তৈরি
gh gist create backup.sh                                 # default-এ secret
gh gist create backup.sh --public -d "Postgres backup"   # public, বিবরণ সহ
gh gist create a.yml b.yml -d "Compose example"          # কয়েকটি file
echo "hello" | gh gist create -f note.txt                # stdin (pipe) থেকে, file-এর নাম দিয়ে
gh gist create backup.sh --web                           # তৈরি করে browser-এ খোলা

# তালিকা ও দেখা
gh gist list                       # আপনার gist (ID, বিবরণ, file, visibility)
gh gist list --public
gh gist view <id>                  # content দেখায়
gh gist view <id> --raw -f backup.sh   # একটি file, raw
gh gist view <id> --web            # browser-এ খোলা

# Edit
gh gist edit <id>                  # আপনার editor খোলে
gh gist edit <id> -a newfile.txt   # একটি file যোগ
gh gist edit <id> -d "New description"

# Clone ও delete
gh gist clone <id>
gh gist delete <id>
```

**Windows PowerShell:** একই `gh` command হুবহু কাজ করে।

---

## 12.5 Gist আসলে Git repository

প্রতিটি Gist একটি আসল Git repo। আপনি এটি clone, commit ও push করতে পারেন:

```bash
git clone https://gist.github.com/<gist-id>.git my-gist
#   অথবা SSH:  git clone git@gist.github.com:<gist-id>.git my-gist
cd my-gist

echo "# extra line" >> backup.sh
git add backup.sh
git commit -m "Add comment"
git push
```

Gist page refresh করুন: পরিবর্তন ও একটি নতুন revision দেখা যাবে। GitHub-এর মতোই authentication প্রযোজ্য (Module 06-এর Credential Manager, token বা SSH key)।

সীমাবদ্ধতা: কোনো subfolder নেই (folder push করলে reject হয়), আর default ছাড়া অন্য branch website-এ দেখা যায় না।

---

## 12.6 REST API দিয়ে Gist (automation)

Script ও CI-এর জন্য, **gist** scope-সহ token (classic PAT) বা **Gists: write** account permission-সহ token (fine-grained PAT) দিয়ে API ব্যবহার করে Gist তৈরি করা যায়:

```bash
curl -X POST https://api.github.com/gists \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  -d '{"description":"Build log","public":false,"files":{"build.log":{"content":"Build OK"}}}'
```

CI-তে `gh gist create build.log` কম টাইপ করে একই কাজ করে (`GH_TOKEN` environment variable-এ token set করুন)।

---

## 12.7 Gist-এর ভালো অভ্যাস

- একটি পরিষ্কার **description** ও ভালো **filename** লিখুন (পরে খুঁজে পেতে এগুলোই কাজে লাগে)।
- একাধিক file-এর Gist-এ ব্যবহার বোঝাতে একটি ছোট `README.md` file রাখুন।
- অন্যদের কাজের Gist star করুন; সেগুলো **Starred**-এর অধীনে দেখা যায়।
- প্রতিটি Gist-কে সম্ভাব্য public হিসেবে ধরুন। Link share করার আগে `git log -p` চালিয়ে নিশ্চিত হোন কোনো পুরনো revision-এ কোনো secret ঢুকে যায়নি।
- ভুল করে কোনো Gist-এ secret রেখে ফেললে: **আগে secret rotate করুন**, তারপর Gist delete করুন (শুধু edit করা যথেষ্ট নয়, কারণ পুরনো revision থেকে যায়)।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Gist vs repository এবং public vs secret Gist ব্যাখ্যা করতে
- [ ] Web-এ একটি Gist তৈরি, edit, embed ও delete করতে
- [ ] `gh gist` দিয়ে Gist পরিচালনা করতে
- [ ] একটি Gist clone করে Git দিয়ে পরিবর্তন push করতে

## 🧪 Practice

1. Web-এ দুটি file দিয়ে একটি secret Gist তৈরি করুন: `README.md` ও `hello.sh`।
2. দুবার edit করার পর এর **Revisions** দেখুন।
3. Terminal থেকে `gh gist create` দিয়ে একটি public Gist তৈরি করে `gh gist list` দিয়ে দেখুন।
4. Git দিয়ে একটি Gist clone করে একটি লাইন যোগ করে push করুন, এবং website-এ নতুন revision নিশ্চিত করুন।
5. Raw URL ব্যবহার করে `curl` দিয়ে একটি file আনুন।

---

[⬅ পূর্ববর্তী: GitHub Desktop ও VS Code](11-github-desktop-and-vscode.md) | [Course home](README.md) | [পরবর্তী: Advanced Git ➡](13-advanced-git.md)
