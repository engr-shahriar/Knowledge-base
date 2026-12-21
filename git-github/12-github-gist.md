# Module 12: GitHub Gist

[⬅ Previous: GitHub Desktop & VS Code](11-github-desktop-and-vscode.md) | [Course home](README.md) | [Next: Advanced Git ➡](13-advanced-git.md)

**Level:** Intermediate · **Time:** 45 minutes · **Hands-on:** yes

---

## 12.1 What is a Gist?

A **Gist** (https://gist.github.com) is a lightweight way to share **one or a few files**: a script, a config snippet, notes, a log excerpt. Think of it as a "pastebin with Git superpowers".

| | Repository | Gist |
|---|---|---|
| Size | Whole projects | Snippets, single scripts |
| Folders | ✅ Yes | ❌ No (flat list of files) |
| Issues, PRs, Actions | ✅ Yes | ❌ No (comments only) |
| Version history | ✅ Yes | ✅ Yes (every edit is a Git commit) |
| Can be cloned/pushed with Git | ✅ Yes | ✅ Yes |
| Forkable, starrable | ✅ Yes | ✅ Yes |

**Typical DevOps uses:** sharing a bash one-liner with a teammate, a sample `docker-compose.yml`, a Kubernetes manifest for a bug report, personal "dotfiles" snippets, an install script others can `curl`.

### Public vs Secret

| Type | Who can see it | Searchable? |
|---|---|---|
| **Public** | Everyone | Yes, appears in Discover and search |
| **Secret** | Anyone **with the link** | No |

⚠️ **"Secret" is not private.** Anyone who gets the URL can read it. **Never put passwords, tokens or keys in any Gist.** For truly private material use a private repository.

You can change a secret Gist to public, but **not** a public Gist back to secret (you'd have to delete and recreate it).

---

## 12.2 Create a Gist on the website

1. Go to **https://gist.github.com** (logged in).
2. **Gist description:** e.g. "Backup script for PostgreSQL".
3. **Filename including extension:** e.g. `pg_backup.sh`. The extension gives syntax highlighting (`.md` renders as formatted Markdown).
4. Paste the content.
5. **Add file** if you want more files in the same Gist.
6. Click the dropdown on the green button: **Create secret gist** or **Create public gist**.

### Edit, delete, and see history

- On the Gist page: **Edit**, **Delete**, **Star**, **Fork**.
- **Revisions** tab shows every change, with diffs, just like `git log -p`.
- **Your gists:** click your avatar → **Your gists**, or `https://gist.github.com/<username>`.

---

## 12.3 Share and use a Gist

Each Gist has a URL like `https://gist.github.com/<username>/<gist-id>`.

| Want | How |
|---|---|
| Link to it | Copy the page URL |
| Embed in a website/blog | **Embed** dropdown → copy the `<script src="https://gist.github.com/<user>/<id>.js"></script>` tag |
| Raw file (for `curl`/`wget`) | Click **Raw** on a file. The URL looks like `https://gist.githubusercontent.com/<user>/<id>/raw/<file>` |
| Download all | **Download ZIP** |

```bash
# Download a script from a gist
curl -fsSL https://gist.githubusercontent.com/<user>/<id>/raw/pg_backup.sh -o pg_backup.sh
```

⚠️ Running `curl … | bash` from a Gist means running whatever is in it **now**. For anything important, pin to a specific revision (the Raw URL of a revision includes the commit hash) and read the script before running it.

---

## 12.4 Gists from the command line (GitHub CLI)

You logged in with `gh auth login` in Module 06. Now:

```bash
# Create
gh gist create backup.sh                                 # secret by default
gh gist create backup.sh --public -d "Postgres backup"   # public, with description
gh gist create a.yml b.yml -d "Compose example"          # several files
echo "hello" | gh gist create -f note.txt                # from stdin (pipe), naming the file
gh gist create backup.sh --web                           # create then open in browser

# List & view
gh gist list                       # your gists (ID, description, files, visibility)
gh gist list --public
gh gist view <id>                  # print contents
gh gist view <id> --raw -f backup.sh   # one file, raw
gh gist view <id> --web            # open in browser

# Edit
gh gist edit <id>                  # opens your editor
gh gist edit <id> -a newfile.txt   # add a file
gh gist edit <id> -d "New description"

# Clone & delete
gh gist clone <id>
gh gist delete <id>
```

**Windows PowerShell:** the same `gh` commands work identically.

---

## 12.5 Gists are Git repositories

Every Gist is a real Git repo. You can clone it, commit and push:

```bash
git clone https://gist.github.com/<gist-id>.git my-gist
#   or SSH:  git clone git@gist.github.com:<gist-id>.git my-gist
cd my-gist

echo "# extra line" >> backup.sh
git add backup.sh
git commit -m "Add comment"
git push
```

Refresh the Gist page: the change and a new revision appear. The same authentication as GitHub applies (Credential Manager, token or SSH key from Module 06).

Limitations: no subfolders (pushing a folder is rejected), and branches other than the default aren't shown on the website.

---

## 12.6 Gist via the REST API (automation)

For scripts and CI, you can create Gists with the API using a token that has the **gist** scope (classic PAT) or **Gists: write** account permission (fine-grained PAT):

```bash
curl -X POST https://api.github.com/gists \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  -d '{"description":"Build log","public":false,"files":{"build.log":{"content":"Build OK"}}}'
```

In CI, `gh gist create build.log` does the same thing with less typing (set the `GH_TOKEN` environment variable to the token).

---

## 12.7 Good Gist habits

- Write a clear **description** and good **filenames** (they're how you find things later).
- Put a short `README.md` as a file in multi-file Gists to explain usage.
- Star useful Gists by others; they appear under **Starred**.
- Treat every Gist as potentially public. Run `git log -p` before sharing a link to make sure no secret slipped into an old revision.
- If you accidentally put a secret in a Gist: **rotate the secret first**, then delete the Gist (editing it isn't enough, because old revisions remain).

---

## ✅ Checkpoint: You can now…

- [ ] Explain Gist vs repository, and public vs secret Gists
- [ ] Create, edit, embed and delete a Gist on the web
- [ ] Manage Gists with `gh gist`
- [ ] Clone a Gist and push changes with Git

## 🧪 Practice

1. Create a secret Gist on the web with two files: `README.md` and `hello.sh`.
2. Look at its **Revisions** after editing it twice.
3. Create a public Gist from the terminal with `gh gist create`, then list it with `gh gist list`.
4. Clone a Gist with Git, add a line, push, and confirm the new revision on the website.
5. Fetch one file with `curl` using its Raw URL.

---

[⬅ Previous: GitHub Desktop & VS Code](11-github-desktop-and-vscode.md) | [Course home](README.md) | [Next: Advanced Git ➡](13-advanced-git.md)
