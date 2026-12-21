# Module 05: Vim in Depth

[⬅ পূর্ববর্তী: Text দেখা, Pipe ও nano](04-text-viewing-pipes-nano.md) | [Course home](README.md) | [পরবর্তী: grep ও Regex ➡](06-grep-and-regex.md)

**Level:** Beginner → Intermediate · **সময়:** ৩–৪ ঘণ্টা (তারপর প্রতিদিন অভ্যাস) · **Hands-on:** হ্যাঁ

---

## 5.1 কেন vim?

- প্রায় **প্রতিটা** Linux/Unix system-এ `vi` থাকে: minimal server, rescue mode, container, router।
- Mouse ছাড়া, keyboard থেকে হাত না সরিয়ে অবিশ্বাস্য দ্রুত edit।
- RHCSA-র মতো certification exam-এ vi জানা কার্যত আবশ্যক।

```bash
vim file.txt         # খোলো (না থাকলে নতুন)
vim +42 file.txt     # ৪২ নম্বর লাইনে খোলো
vim +/Listen httpd.conf   # প্রথম "Listen"-এ খোলো
vimtutor             # ৩০ মিনিটের অসাধারণ built-in tutorial ⭐
```

> 🔴 **RHEL minimal:** শুধু `vi` (vim-minimal) থাকে। পূর্ণ vim: `sudo dnf install vim-enhanced`
> 🟠 **Ubuntu:** `vim.tiny` থাকে। পূর্ণ vim: `sudo apt install vim`

---

## 5.2 Mode: vim-এর মূল রহস্য

Vim-এ keyboard-এর একই key ভিন্ন mode-এ ভিন্ন কাজ করে।

```
                 i, a, o, I, A, O
   ┌──────────┐ ───────────────────► ┌──────────┐
   │  NORMAL  │                      │  INSERT  │  ← টাইপ করা
   │ (command)│ ◄─────────────────── │          │
   └──────────┘        Esc           └──────────┘
     │    ▲  │ ▲
   : │ Esc│  │ │ Esc
     ▼    │  v,V,Ctrl+v
   ┌──────────┐   ┌──────────┐
   │ COMMAND- │   │  VISUAL  │  ← select করা
   │   LINE   │   │          │
   └──────────┘   └──────────┘
```

**সোনার নিয়ম:** কিছু বুঝতে না পারলে **Esc** চাপুন (দুইবার)। আপনি Normal mode-এ ফিরে আসবেন।

### আটকে গেছেন? Save ও বের হওয়া

| Command | কাজ |
|---|---|
| `:w` | save (write) |
| `:q` | বের হও (quit) |
| `:wq` বা `:x` বা `ZZ` | save করে বের হও |
| `:q!` | save না করে জোর করে বের হও |
| `:w !sudo tee %` | sudo ছাড়া খুলেছিলেন? root হিসেবে save করো |
| `:w newname.txt` | অন্য নামে save |

---

## 5.3 Insert mode-এ ঢোকার উপায়

| Key | কোথায় টাইপ শুরু |
|---|---|
| `i` | cursor-এর আগে (insert) |
| `a` | cursor-এর পরে (append) |
| `I` | লাইনের শুরুতে |
| `A` | লাইনের শেষে ⭐ |
| `o` | নিচে নতুন লাইন ⭐ |
| `O` | উপরে নতুন লাইন |
| `s` | অক্ষর মুছে insert |
| `cc` / `S` | পুরো লাইন মুছে insert |

---

## 5.4 Normal mode-এ চলাফেরা (motion)

| Key | কোথায় যাবে |
|---|---|
| `h j k l` | বাম, নিচ, উপর, ডান (arrow-ও চলে) |
| `w` / `b` | পরের / আগের শব্দের শুরু |
| `e` | শব্দের শেষ |
| `0` / `^` / `$` | লাইনের একদম শুরু / প্রথম অক্ষর / শেষ |
| `gg` / `G` | file-এর শুরু / শেষ |
| `42G` বা `:42` | ৪২ নম্বর লাইন |
| `Ctrl+d` / `Ctrl+u` | আধা পাতা নিচে / উপরে |
| `%` | মিলানো bracket `( ) { } [ ]`-এ লাফ |
| `fx` / `Fx` | এই লাইনে পরের / আগের `x` অক্ষরে |
| `{` / `}` | আগের / পরের paragraph (খালি লাইন) |

**সংখ্যা দিয়ে গুণ:** `5j` = ৫ লাইন নিচে, `3w` = ৩ শব্দ সামনে।

---

## 5.5 Vim-এর ভাষা: Operator + Motion

Vim একটা ভাষার মতো: **ক্রিয়া (operator) + কতদূর (motion)**।

| Operator | মানে |
|---|---|
| `d` | delete (আসলে cut) |
| `c` | change (মুছে insert mode) |
| `y` | yank (copy) |
| `>` / `<` | indent বাড়াও / কমাও |
| `gU` / `gu` | বড় হাতের / ছোট হাতের অক্ষর |

| উদাহরণ | পড়ুন এভাবে | কাজ |
|---|---|---|
| `dw` | delete word | শব্দ মুছো |
| `d$` বা `D` | delete to end | লাইনের বাকি মুছো |
| `dd` | — | পুরো লাইন মুছো |
| `5dd` | — | ৫ লাইন মুছো |
| `dG` | delete to end of file | এখান থেকে শেষ পর্যন্ত মুছো |
| `cw` | change word | শব্দ বদলাও |
| `yy` | — | লাইন copy |
| `y3j` | yank 3 down | এই + নিচের ৩ লাইন copy |
| `>>` | — | লাইন indent |

### Text object: "ভেতরে" ও "সহ"

| Command | কাজ |
|---|---|
| `ciw` | change inner word: cursor যে শব্দে আছে সেটা বদলাও ⭐ |
| `ci"` | `"..."`-এর ভেতরের লেখা বদলাও ⭐ |
| `di(` | `( )`-এর ভেতর মুছো |
| `da{` | `{ }` সহ পুরো block মুছো |
| `yip` | পুরো paragraph copy |

**উদাহরণ:** `server_name example.com;` লাইনে `example`-এর উপর cursor রেখে `ciw` → টাইপ `mysite` → `Esc`।

### অন্যান্য একক-key কাজ

| Key | কাজ |
|---|---|
| `x` | cursor-এর অক্ষর মুছো |
| `r` + অক্ষর | এক অক্ষর বদলাও |
| `p` / `P` | paste (পরে / আগে) |
| `u` | undo ⭐ |
| `Ctrl + r` | redo |
| `.` | শেষ পরিবর্তন আবার করো ⭐ (vim-এর superpower) |
| `J` | নিচের লাইন এই লাইনে জোড়া লাগাও |
| `~` | অক্ষরের case উল্টাও |

---

## 5.6 খোঁজা (Search) — গভীরে

| Command | কাজ |
|---|---|
| `/pattern` | সামনে খোঁজো |
| `?pattern` | পেছনে খোঁজো |
| `n` / `N` | পরের / আগের ফলাফল |
| `*` / `#` | cursor-এর শব্দটা সামনে / পেছনে খোঁজো ⭐ |
| `/\<root\>` | শুধু পুরো শব্দ "root" (`rootkit` নয়) |
| `/^Listen` | লাইনের শুরুতে Listen |
| `/;$` | `;` দিয়ে শেষ হওয়া লাইন |
| `/\cerror` | case-insensitive (`\c`) |
| `:noh` | highlight বন্ধ |

সুবিধার সেটিং: `:set hlsearch incsearch ignorecase smartcase` (smartcase = খোঁজায় বড় হাতের অক্ষর থাকলে তখন case-sensitive)।

---

## 5.7 খুঁজে বদলানো (Substitute) — admin-এর প্রিয়

গঠন:

```
:%s/old/new/gc
 │ │  │   │  │└─ c = প্রতিটায় confirm চাও (y/n/a/q)
 │ │  │   │  └─ g = লাইনের সব মিল (না দিলে প্রতি লাইনে শুধু প্রথমটা)
 │ │  │   └─ নতুন লেখা
 │ │  └─ পুরনো লেখা (regex)
 │ └─ s = substitute
 └─ % = পুরো file (range)
```

| Range | মানে |
|---|---|
| `:s/a/b/` | শুধু বর্তমান লাইন |
| `:%s/a/b/g` | পুরো file |
| `:10,20s/a/b/g` | ১০ থেকে ২০ লাইন |
| `:.,$s/a/b/g` | এখান থেকে শেষ পর্যন্ত |
| `:'<,'>s/a/b/g` | visual mode-এ select করা অংশ |

### বাস্তব উদাহরণ

```vim
:%s/8080/9090/g                       " সব port 8080 → 9090
:%s/^#\s*PermitRootLogin.*/PermitRootLogin no/   " commented লাইন ঠিক করো
:%s/\s\+$//e                          " লাইনের শেষের অপ্রয়োজনীয় space মুছো (e = মিল না পেলে error নয়)
:%s#/var/www/old#/srv/www/new#g       " / থাকলে আলাদা delimiter (#) ব্যবহার
:g/^#/d                               " সব comment লাইন মুছো (global command)
:g/^$/d                               " সব খালি লাইন মুছো
:v/ERROR/d                            " ERROR নেই এমন সব লাইন মুছো (শুধু ERROR থাকে)
```

`:g/pattern/command` = যে লাইনে pattern মেলে সেখানে command চালাও। `:v` = যেখানে মেলে না।

---

## 5.8 Visual mode

| Key | কী select করে |
|---|---|
| `v` | অক্ষর ধরে |
| `V` | পুরো লাইন ⭐ |
| `Ctrl + v` | column/block ⭐ |

**Block mode-এর জাদু: একসাথে ১০ লাইন comment করা**
1. প্রথম লাইনের শুরুতে `Ctrl+v`
2. `9j` (নিচের ৯ লাইন)
3. `I` (বড় হাতের i), টাইপ `# `
4. `Esc` → সব লাইনে `# ` বসে যাবে!

Uncomment: `Ctrl+v` দিয়ে `#` column select করে `d`।

---

## 5.9 অনেক file, window ও buffer

```vim
:e /etc/hosts          " অন্য file খোলো
:sp file2  /  :vsp file2   " আড়াআড়ি / খাড়া split
Ctrl+w w               " split-এর মধ্যে ঘোরো
:r /etc/hostname       " অন্য file-এর লেখা এখানে ঢোকাও
:r !date               " command-এর output এখানে ঢোকাও
:!ls                   " vim থেকে shell command চালাও
vimdiff a.conf b.conf  " দুটো config পাশাপাশি পার্থক্য
```

---

## 5.10 Macro ও register (Intermediate+)

**Macro** = key চাপার রেকর্ড, বারবার চালানো।

1. `qa` → register `a`-তে রেকর্ড শুরু
2. কাজ করুন (যেমন `I"<Esc>A",<Esc>j` → লাইনকে `"...",` বানাও ও নিচে যাও)
3. `q` → রেকর্ড বন্ধ
4. `@a` → একবার চালাও, `50@a` → ৫০ বার

---

## 5.11 `~/.vimrc`: আপনার vim সাজান

```vim
syntax on
set number              " লাইন নম্বর
set relativenumber      " আপেক্ষিক নম্বর (5j এর মতো motion সহজ)
set hlsearch incsearch ignorecase smartcase
set expandtab tabstop=4 shiftwidth=4 autoindent
set paste               " বাইরে থেকে paste-এ indent ঠিক থাকে (দরকারে :set nopaste)
set cursorline
autocmd FileType yaml setlocal ts=2 sw=2   " YAML-এ 2 space
```

---

## 5.12 দৈনন্দিন admin cheat-sheet

| কাজ | Vim |
|---|---|
| Config-এ setting খুঁজে বদলানো | `/Port` → `n` → `ciw` → নতুন মান → `Esc` |
| লাইন copy করে নিচে paste | `yyp` |
| লাইন নিচে সরানো | `ddp` |
| পুরো file indent ঠিক | `gg=G` |
| শেষ লাইনে যোগ করা | `GA` বা `Go` |
| ভুল করে মুছে ফেলেছেন | `u` |
| Save না করে পালান | `:q!` |

---

## ✅ Checkpoint

- [ ] চারটা mode ও তাদের মধ্যে যাওয়া-আসা
- [ ] Operator + motion (`dw`, `ciw`, `y3j`, `dG`) বুঝে ব্যবহার
- [ ] `/`, `*`, `n` দিয়ে খোঁজা
- [ ] `:%s///gc` দিয়ে range-সহ বদলানো, `:g` দিয়ে লাইন বাছাই
- [ ] Block visual mode দিয়ে একসাথে comment

## 🧪 Practice

1. `vimtutor` পুরোটা শেষ করুন (৩০ মিনিট)। এক সপ্তাহ প্রতিদিন একবার।
2. `cp /etc/ssh/sshd_config ~/sshd_test` করে vim-এ: সব comment লাইন মুছুন (`:g/^#/d`), খালি লাইন মুছুন, কত লাইন বাকি থাকল দেখুন।
3. একই file-এ `Port 22` কে `Port 2222` বানান শুধু `/`, `ciw` দিয়ে।
4. ২০টা IP লাইন বানিয়ে macro দিয়ে প্রতিটাকে `allow 1.2.3.4;` রূপে রূপান্তর করুন।
5. এক সপ্তাহ nano না ছুঁয়ে শুধু vim ব্যবহার করুন। 💪

---

[⬅ পূর্ববর্তী: Text দেখা, Pipe ও nano](04-text-viewing-pipes-nano.md) | [Course home](README.md) | [পরবর্তী: grep ও Regex ➡](06-grep-and-regex.md)
