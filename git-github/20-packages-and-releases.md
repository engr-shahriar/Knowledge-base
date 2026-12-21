# Module 20: GitHub Packages ও Releases

[⬅ পূর্ববর্তী: Wiki, Discussions ও Pages](19-wiki-discussions-pages.md) | [Course home](README.md) | [পরবর্তী: Copilot ও Agents ➡](21-copilot-and-agents.md)

**Level:** Intermediate → Expert · **সময়:** ১.৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 20.1 Package কী? (একদম গোড়া থেকে)

একটি **package** হলো তৈরি করা, ব্যবহারের জন্য প্রস্তুত software-এর একটি বান্ডিল, যা অন্যরা একটি command দিয়েই install করতে পারে।

উপমা: Source code হলো রান্নার রেসিপি; package হলো রান্না করা খাবার packet-এ ভরা, যা যে কেউ নিয়ে খেতে পারে। আর **package registry** হলো সেই দোকান যেখানে packet গুলো সাজানো থাকে।

| ভাষা/tool | Package-এর রূপ | Public registry | Install command |
|---|---|---|---|
| JavaScript | npm package | npmjs.com | `npm install` |
| Python | wheel/sdist | PyPI | `pip install` |
| Java | JAR | Maven Central | `mvn` / `gradle` |
| .NET | NuGet | nuget.org | `dotnet add package` |
| Ruby | gem | rubygems.org | `gem install` |
| যেকোনো app | **Container image** | Docker Hub | `docker pull` |

---

## 20.2 GitHub Packages কী?

**GitHub Packages** হলো GitHub-এর নিজস্ব package registry। আপনার code যেখানে আছে, package-ও সেখানেই রাখতে পারেন, একই permission ও login দিয়ে।

সমর্থিত registry:

| Registry | Hostname |
|---|---|
| **Container registry** (Docker/OCI image) | `ghcr.io` |
| npm | `npm.pkg.github.com` |
| Maven / Gradle | `maven.pkg.github.com` |
| NuGet | `nuget.pkg.github.com` |
| RubyGems | `rubygems.pkg.github.com` |

⚠️ **Python (PyPI) package GitHub Packages সমর্থন করে না।** Python-এর জন্য PyPI ব্যবহার করুন, অথবা wheel file Release-এ রাখুন (20.6)।

### কেন ব্যবহার করবেন

- Private package: company-র ভেতরের library শুধু team-এর জন্য।
- Actions-এর সাথে সহজ যুক্তি: built-in `GITHUB_TOKEN` দিয়েই publish।
- Package page-এ কোন repo ও কোন commit থেকে তৈরি তা দেখায়।

### খরচ

- **Public package: free।**
- Private package: আপনার plan অনুযায়ী নির্দিষ্ট পরিমাণ storage ও data transfer free, তারপর খরচ (Settings → Billing-এ দেখুন)। Payment method না থাকলে quota শেষে ব্যবহার বন্ধ হয়।

---

## 20.3 Authentication

GitHub Packages-এ login করতে লাগে:

| কোথা থেকে | কী দিয়ে |
|---|---|
| **GitHub Actions** | `${{ secrets.GITHUB_TOKEN }}` (workflow-এ `permissions: packages: write`) |
| **আপনার কম্পিউটার** | **Personal access token (classic)** যাতে `read:packages` (download), `write:packages` (publish), `delete:packages` (মোছা) scope আছে |

Token তৈরি: Settings → Developer settings → Personal access tokens → **Tokens (classic)** → scope tick দিন (Module 06)।

💡 Fine-grained token এখনো সব registry-তে কাজ করে না, তাই Packages-এর জন্য classic token-ই নিরাপদ পছন্দ। মেয়াদ (expiration) অবশ্যই দিন।

---

## 20.4 Container registry (ghcr.io): হাতে-কলমে

DevOps-এ সবচেয়ে বেশি ব্যবহৃত অংশ।

### Login

```bash
# Linux / macOS / Git Bash
export CR_PAT=<your-classic-token>
echo $CR_PAT | docker login ghcr.io -u <your-username> --password-stdin
```

```powershell
# Windows PowerShell
$env:CR_PAT = "<your-classic-token>"
$env:CR_PAT | docker login ghcr.io -u <your-username> --password-stdin
```

### Build, tag, push

```bash
docker build -t ghcr.io/<your-username>/hello-app:1.0.0 .
docker push ghcr.io/<your-username>/hello-app:1.0.0
```

Image-এর নাম অবশ্যই **ছোট হাতের অক্ষরে** হতে হবে।

### Image-কে repo-র সাথে যুক্ত করা

Dockerfile-এ একটি label দিন, তাহলে package page repo-তে দেখাবে এবং repo-র permission ব্যবহার করবে:

```dockerfile
LABEL org.opencontainers.image.source=https://github.com/<your-username>/hello-app
```

### Pull

```bash
docker pull ghcr.io/<your-username>/hello-app:1.0.0
```

Public image হলে login ছাড়াই pull করা যায়।

### Actions দিয়ে স্বয়ংক্রিয় push

[Module 14](14-github-actions-cicd.md)-এর অংশ 14.6-এ একটি সম্পূর্ণ workflow আছে (tag push হলে image build করে ghcr.io-তে push করে)।

---

## 20.5 npm package publish (উদাহরণ)

1. `package.json`-এ নাম অবশ্যই **scope** সহ, যা আপনার username/org:

```json
{
  "name": "@your-username/string-utils",
  "version": "1.0.0",
  "publishConfig": {
    "registry": "https://npm.pkg.github.com"
  },
  "repository": "https://github.com/your-username/string-utils"
}
```

2. Project-এ একটি `.npmrc` file:

```
@your-username:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}
```

3. Publish:

```bash
export NODE_AUTH_TOKEN=<classic-token-with-write:packages>
npm publish
```

4. অন্য project-এ install: একই `.npmrc` রেখে `npm install @your-username/string-utils`।

Actions-এ publish:

```yaml
permissions:
  contents: read
  packages: write
steps:
  - uses: actions/checkout@v7
  - uses: actions/setup-node@v7
    with:
      node-version: 22
      registry-url: https://npm.pkg.github.com
  - run: npm ci && npm publish
    env:
      NODE_AUTH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

---

## 20.6 Package পরিচালনা

- **কোথায় দেখবেন:** আপনার profile → **Packages** tab, অথবা repo-র Code page-এর ডানে **Packages**।
- **Package settings** (package page → ⚙️ Package settings):
  - **Visibility**: Public/Private (⚠️ একবার public করলে আর private করা যায় না)।
  - **Manage access**: কোন user/team/repo পড়তে বা লিখতে পারবে।
  - **Manage Actions access**: কোন repo-র workflow এটি ব্যবহার করতে পারবে।
  - **Delete package / version**: ভুল version মুছে ফেলা।
- পুরনো image পরিষ্কার: ⋯ → Delete version, অথবা Actions-এ `actions/delete-package-versions` দিয়ে automate।

---

## 20.7 Release কী?

**Release** হলো আপনার software-এর একটি নির্দিষ্ট version-এর **প্রকাশিত সংস্করণ**, যা একটি Git **tag**-এর উপর ভিত্তি করে তৈরি। এতে থাকে:

- Version নাম (যেমন `v1.2.0`) ও title।
- **Release notes**: কী নতুন, কী ঠিক হয়েছে।
- **Assets**: download-যোগ্য file (`.exe`, `.zip`, `.deb`, binary); প্রতিটি file সর্বোচ্চ 2 GB।
- Source code-এর zip ও tar.gz স্বয়ংক্রিয়ভাবে।

| | Tag | Release | Package |
|---|---|---|---|
| কী | একটি commit-এর নাম (Git-এর জিনিস) | Tag + notes + download file (GitHub-এর page) | Package manager দিয়ে install-যোগ্য বান্ডিল |
| কোথায় | Git history-তে | Repo-র Releases page | Registry (ghcr.io, npm…) |

---

## 20.8 Release তৈরি

### Website থেকে

1. Repo → ডানে **Releases** → **Draft a new release** (বা **Create a new release**)।
2. **Choose a tag**: বিদ্যমান tag বাছুন বা নতুন নাম লিখে "Create new tag" (কোন branch থেকে তা বেছে নিন)।
3. Title দিন, যেমন `v1.2.0 – Backup improvements`।
4. **Generate release notes** click করুন: শেষ release থেকে merge হওয়া PR ও contributor-দের তালিকা স্বয়ংক্রিয়ভাবে লেখা হয়।
5. File টেনে এনে **assets** হিসেবে যোগ করুন।
6. বিকল্প:
   - ✅ **Set as a pre-release**: beta/RC version-এর জন্য।
   - ✅ **Set as the latest release**: স্থিতিশীল version।
   - **Save draft**: পরে প্রকাশ করতে।
7. **Publish release**।

### CLI থেকে

```bash
git tag -a v1.2.0 -m "v1.2.0"
git push origin v1.2.0
gh release create v1.2.0 ./dist/app-linux.tar.gz ./dist/app-windows.zip \
  --title "v1.2.0" --generate-notes
gh release list
gh release view v1.2.0
gh release download v1.2.0 --pattern "*.zip"
gh release upload v1.2.0 ./dist/checksums.txt
gh release create v1.3.0-rc1 --prerelease --generate-notes
gh release delete v1.2.0 --cleanup-tag
```

### Release notes-কে শ্রেণিতে ভাগ করা

`.github/release.yml`:

```yaml
changelog:
  exclude:
    labels: [ignore-for-release]
  categories:
    - title: 🚀 Features
      labels: [enhancement]
    - title: 🐛 Bug fixes
      labels: [bug]
    - title: 📚 Documentation
      labels: [documentation]
    - title: Other changes
      labels: ["*"]
```

এখন "Generate release notes" PR-এর label দেখে আলাদা ভাগে সাজাবে।

### Actions দিয়ে স্বয়ংক্রিয় release

```yaml
name: Release
on:
  push:
    tags: ["v*"]
permissions:
  contents: write
jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: tar czf app.tar.gz src/
      - run: gh release create "$GITHUB_REF_NAME" app.tar.gz --generate-notes
        env:
          GH_TOKEN: ${{ github.token }}
```

Tag push করলেই build হয়ে release তৈরি হয়।

### Latest release-এর স্থায়ী download link

```
https://github.com/<owner>/<repo>/releases/latest
https://github.com/<owner>/<repo>/releases/latest/download/app-linux.tar.gz
```

Install script-এ এটি দারুণ কাজে লাগে।

---

## 20.9 Deployments ও Environments (সংক্ষেপে)

Repo-র ডান পাশে **Deployments** অংশ দেখায় কোন environment-এ (যেমন `production`, `github-pages`) শেষ কবে কোন commit deploy হয়েছে। Actions-এ `environment:` ব্যবহার করলে এটি স্বয়ংক্রিয়ভাবে পূরণ হয় ([Module 14](14-github-actions-cicd.md)-এর অংশ 14.7)।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Package, registry ও GitHub Packages কী তা ব্যাখ্যা করতে
- [ ] Classic token দিয়ে ghcr.io-তে login করে image push/pull করতে
- [ ] একটি npm package GitHub Packages-এ publish ও install করতে
- [ ] Package-এর visibility ও access পরিচালনা করতে
- [ ] Tag, Release ও Package-এর পার্থক্য বলতে
- [ ] Website, `gh` ও Actions দিয়ে release notes ও asset সহ release তৈরি করতে

## 🧪 Practice

1. `read:packages` ও `write:packages` সহ একটি classic token (৭ দিনের মেয়াদ) তৈরি করুন।
2. একটি ছোট Dockerfile (`FROM alpine` + `CMD ["echo","hello"]`) build করে ghcr.io-তে push করুন, তারপর package-টি public করে অন্য folder থেকে login ছাড়া pull করুন।
3. `git-practice`-এ `.github/release.yml` যোগ করুন, কয়েকটি label-যুক্ত PR merge করুন, তারপর "Generate release notes" দিয়ে `v1.0.0` release তৈরি করুন।
4. `gh release create v1.1.0-rc1 --prerelease` চালিয়ে একটি pre-release বানান।
5. উপরের "Release" workflow যোগ করে একটি tag push করে দেখুন release নিজে থেকেই তৈরি হয়।

---

[⬅ পূর্ববর্তী: Wiki, Discussions ও Pages](19-wiki-discussions-pages.md) | [Course home](README.md) | [পরবর্তী: Copilot ও Agents ➡](21-copilot-and-agents.md)
