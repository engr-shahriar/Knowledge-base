# Module 08: Desktop আর Mobile App বিস্তারিত

> **কেন এটা জরুরি:** Desktop app-এই Claude আপনার কম্পিউটারের অংশ হয়ে ওঠে: এটা local tool, আপনার file (অনুমতি সাপেক্ষে), Cowork আর Claude Code ব্যবহার করতে পারে। Mobile app voice আর camera সহ Claude-কে আপনার পকেটে এনে দেয়।

**সময়:** ১ ঘণ্টা · **Level:** Power user

---

## Part A: Desktop app (Windows, Linux, macOS)

### ১. Browser-এর বদলে desktop app কেন?

| Feature | Browser | Desktop app |
|---|---|---|
| Chat, project, artifact, skill, connector | ✅ | ✅ |
| Global keyboard shortcut / যেকোনো জায়গা থেকে quick entry | ❌ | ✅ |
| **Local extension** (আপনার কম্পিউটারে চলা MCP server: file, terminal, local app) | ❌ | ✅ |
| **Cowork** (আপনার file আর app-এ কাজ করা agent) | ❌ | ✅ |
| Graphical interface সহ **Claude Code** | আংশিক (web version) | ✅ |
| Chat-এ screenshot / window share | সীমিত | ✅ |
| Voice dictation | ✅ | ✅ |

Installation [Module 02](02-getting-started.md)-এ দেখানো হয়েছে।

### ২. Desktop app-এর ভেতরের তিনটা mode

Desktop app-এর সাম্প্রতিক version-এ একটা mode switcher আছে (নাম কিছুটা ভিন্ন হতে পারে):

```
┌────────┬─────────┬────────┐
│  Chat  │ Cowork  │  Code  │
└────────┴─────────┴────────┘
```

- **Chat:** স্বাভাবিক claude.ai অভিজ্ঞতা।
- **Cowork:** Claude-কে একটা কাজ আর একটা folder দিন; এটা পরিকল্পনা করে কাজটা করে দেয় (Module 09)।
- **Code:** visual interface সহ Claude Code: folder/repo বাছুন, diff review করুন, পরিবর্তন অনুমোদন করুন (Module 10)।

### ৩. Quick entry আর shortcut

- App-এর settings-এ **global shortcut** চালু করুন, যাতে যেকোনো window-এর উপর Claude-কে ডাকতে পারেন (যেমন একটা modifier key দুবার চাপা বা আপনার বাছাই করা key combination)।
- দ্রুত প্রশ্ন করতে, screenshot paste করতে, বা app না বদলেই selected text পাঠাতে এটা ব্যবহার করুন।
- `Ctrl+N` / `Cmd+N` সাধারণত নতুন chat শুরু করে; `Ctrl+K` / `Cmd+K` search খোলে। আপনার version-এ *Help → Keyboard shortcuts* দেখুন।

### ৪. Desktop extension (local MCP server সহজে)

**কী:** Extension দিয়ে Claude **আপনার কম্পিউটারে চলা** tool ব্যবহার করতে পারে: একটা folder পড়া/লেখা, local database query, কোনো app নিয়ন্ত্রণ, কোনো CLI চালানো। এগুলো আসলে প্যাকেজ করা **MCP server** (Module 12), যা এক click-এ install হয়।

**Extension install করা**

1. Desktop app খুলুন → **Settings → Extensions** (বা *Connectors → Browse extensions*)।
2. Directory ঘুরে দেখুন (যেমন *Filesystem*, *Windows/Mac control*, database tool)।
3. **Install**-এ click করুন, তারপর configure করুন (যেমন Filesystem কোন folder দেখতে পারবে তা বাছুন)।
4. Chat-এ tools menu থেকে চালু করে বলুন: *"আমার Downloads folder-এর PDF গুলোর list দাও আর বিষয় অনুযায়ী ভাগ করো।"*

কেউ আপনাকে একটা extension file (`.mcpb`) দিলে সেটাও install করা যায়: *Settings → Extensions → Advanced → Install extension...*।

⚠️ **নিরাপত্তা:** একটা extension আপনার কম্পিউটারে যা বলে তা-ই করতে পারে। শুধু official directory বা বিশ্বস্ত মানুষের কাছ থেকে install করুন, সবচেয়ে সীমিত folder access দিন, আর *Allow*-এ click করার আগে অনুমোদনের prompt পড়ুন।

### ৫. Local MCP server হাতে যোগ করা (advanced)

কোনো tool extension হিসেবে প্যাকেজ করা না থাকলে desktop config file-এ যোগ করতে পারেন:

| OS | Config file |
|---|---|
| 🪟 Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| 🐧 Linux | `~/.config/Claude/claude_desktop_config.json` |
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |

**Settings → Developer → Edit Config** থেকে খুলুন। উদাহরণ (Node.js install থাকতে হবে):

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "C:\\Users\\YOU\\Documents\\Notes"]
    }
  }
}
```

Linux-এ path দেখতে হবে `"/home/you/Documents/Notes"`-এর মতো। App পুরোপুরি বন্ধ করে আবার চালু করুন; tool গুলো chat-এর tools menu-তে দেখা যাবে। বিস্তারিত Module 12-এ।

### ৬. Claude in Chrome

**Claude in Chrome** extension (Pro ও উপরে) দিয়ে Claude আপনার browser দেখতে ও কাজ করতে পারে: site-এ যাওয়া, click করা, form পূরণ, tab তুলনা। Chrome Web Store থেকে install করুন, sign in করুন, আর site permission দিন। যে কাজে website লাগে সেখানে Cowork বা Claude Code-এর সাথে মিলিয়ে ব্যবহার করুন।

⚠️ সংবেদনশীল site-এ (banking, admin console) এটা কী করছে খেয়াল রাখুন। ঝুঁকিপূর্ণ কাজের আগে এটা অনুমতি চায়; সেটা এভাবেই রাখুন।

### ৭. Linux tips

- আপনার distribution-এর official package না থাকলে chat-এর জন্য browser ব্যবহার করুন আর terminal-এ **Claude Code** install করুন: এটা যেকোনো Linux machine-এ শক্তিশালী agent দেয়, GUI ছাড়া server-সহ (Module 10)।
- Wayland-এ global shortcut আপনার desktop environment-এর keyboard settings দিয়ে সেট করতে হতে পারে।

---

## Part B: Mobile app (Android আর iPhone)

### ৮. Mobile যেসব কাজে সেরা

| Feature | কীসের জন্য |
|---|---|
| **Voice mode** | হাত না লাগিয়ে কথোপকথন: হাঁটতে হাঁটতে brainstorm, ভাষা অনুশীলন, interview-এর মহড়া |
| **Camera / ছবি** | Document, রসিদ, whiteboard, error screen, গাছ, নষ্ট যন্ত্রাংশের ছবি তুলুন |
| **Share sheet** | যেকোনো app থেকে "Share → Claude": web article, PDF, screenshot |
| **Sync হওয়া chat আর project** | Laptop-এ যা শুরু করেছিলেন ফোনে চালিয়ে যান |
| **Connectors** | চলার পথে আপনার calendar, email, Drive নিয়ে প্রশ্ন |
| **ফোনের integration** (যেখানে আছে) | Reminder, calendar event, alarm সেট, জায়গা খোঁজা; home screen-এ widget |

### ৯. Mobile-এ ভালো কাজ করে এমন workflow

- 📸 *"এটা একটা bill-এর ছবি। পরিমাণ, শেষ তারিখ আর account number বের করো, আর শেষ তারিখের ৩ দিন আগে একটা reminder বানাও।"*
- 🎙️ *"DevOps role-এর জন্য ১০ মিনিটের একটা mock interview নাও। একবারে একটা প্রশ্ন করো আর feedback দাও।"*
- 📄 একটা লম্বা article share করুন → *"৩ bullet-এ summary আর পুরোটা পড়ার মতো কিনা বলো।"*
- 🛒 *"এই তাকের ছবিটা দেখো: কোন product-এ প্রতি ১০০ গ্রামে চিনি সবচেয়ে কম?"*
- 🧑‍💻 ফোন থেকে লম্বা সময় চলা Claude Code বা Cowork কাজের খোঁজ নিন আর পরের ধাপ অনুমোদন দিন (আপনার setup remote access support করলে)।

### ১০. Mobile-এর যে settings দেখা উচিত

- Voice: কণ্ঠ আর ভাষা বাছুন।
- Notification: লম্বা কাজ (research, Cowork) শেষ হলে notification পান।
- Permission: camera, microphone, calendar/reminder শুধু ব্যবহার করলে তবেই দিন।

---

## 🛠 Hands-on

1. Desktop app-এ global shortcut সেট করে আজ ৫ বার ব্যবহার করুন।
2. একটা desktop extension install করুন (যেমন শুধু একটা test folder-এর জন্য Filesystem) আর Claude-কে এর file গুছিয়ে দিতে বলুন।
3. Config file খুলুন (Settings → Developer → Edit Config) আর শুধু দেখে নিন, যাতে জানেন এটা কোথায় থাকে।
4. ফোনে একটা document-এর ছবি তুলে তথ্য বের করুন।
5. শিখতে চান এমন কোনো বিষয়ে Claude-এর সাথে ৫ মিনিট voice-এ কথা বলুন।

## ✅ Checkpoint

- [ ] Desktop app এমন কী পারে যা browser পারে না তা জানি।
- [ ] একটা extension install করেছি আর এর access কীভাবে সীমিত করতে হয় জানি।
- [ ] আমার OS-এ `claude_desktop_config.json` কোথায় থাকে জানি।
- [ ] Mobile-এ voice আর camera ব্যবহার করেছি।

**পরবর্তী:** [Module 09: Cowork](09-cowork.md)
