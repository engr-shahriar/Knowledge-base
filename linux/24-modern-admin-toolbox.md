# Module 24: Modern Admin Toolbox — জনপ্রিয় ও কার্যকর tool

[⬅ পূর্ববর্তী: Bash Scripting](23-bash-scripting-for-admins.md) | [Course home](README.md) | [পরবর্তী: Expert Path ও Cheat Sheet ➡](25-expert-path-and-cheatsheet.md)

**Level:** Intermediate → Advanced · **সময়:** ৪–৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

এই module-এ প্রতিটা tool-এর জন্য: **কী, কেন, install, মূল ব্যবহার, উদাহরণ।**

> Install নোট: 🟠 `sudo apt install <pkg>` · 🔴 `sudo dnf install <pkg>` (অনেকগুলোর জন্য আগে `sudo dnf install epel-release`)

---

## 24.1 tmux: কখনো কাজ হারাবেন না ⭐

**কী:** Terminal multiplexer। এক SSH connection-এ অনেক window/pane, আর connection কাটলেও ভেতরের কাজ চলতে থাকে।

**কেন:** ৩ ঘণ্টার database migration চলছে, Wi-Fi কেটে গেল → tmux ছাড়া সব শেষ; tmux-এ আবার ঢুকে দেখবেন চলছে।

```bash
tmux new -s work          # "work" নামে session
# কাজ... তারপর Ctrl+b তারপর d = detach (বের হও, কাজ চলবে)
tmux ls                   # session তালিকা
tmux attach -t work       # আবার ঢোকো
tmux kill-session -t work
```

**Prefix = `Ctrl+b`**, তারপর:

| Key | কাজ |
|---|---|
| `d` | detach |
| `c` | নতুন window |
| `n` / `p` / `0-9` | পরের / আগের / নির্দিষ্ট window |
| `,` | window-এর নাম |
| `%` | খাড়া ভাগ (pane) |
| `"` | আড়াআড়ি ভাগ |
| arrow | pane-এ ঘোরো |
| `z` | pane বড়/ছোট (zoom) |
| `x` | pane বন্ধ |
| `[` | scroll/copy mode (`q` বের হতে) |
| `:setw synchronize-panes on` | ⭐ সব pane-এ একসাথে টাইপ (অনেক server-এ একই command) |

`~/.tmux.conf`: `set -g mouse on`, `set -g history-limit 50000`।

> বিকল্প: `screen` (পুরনো, সব জায়গায় থাকে: `screen -S x`, `Ctrl+a d`, `screen -r x`)।

---

## 24.2 htop ও btop: সুন্দর top

```bash
htop        # 🟠 htop · 🔴 htop (EPEL)
btop        # আরও আধুনিক: CPU, mem, disk, network graph একসাথে
```

htop key: `F2` setup, `F3` খোঁজো, `F4` filter, `F5` tree, `F6` sort, `F9` kill, `Space` mark, `u` user, `H` thread লুকাও।

> বিকল্প: `glances` (সবকিছু এক screen-এ, web mode-ও: `glances -w`), `atop` (ইতিহাস রাখে, crash-এর পরে দেখা যায়)।

---

## 24.3 ncdu: disk কে খাচ্ছে?

```bash
sudo ncdu -x /            # -x = এক filesystem
```

Arrow দিয়ে folder-এ ঢুকুন, `d` = মুছো (সাবধান), `n` = নাম অনুযায়ী, `s` = size, `g` = graph। `du | sort`-এর চেয়ে ১০ গুণ আরামদায়ক।

> বিকল্প: `gdu` (খুব দ্রুত, Go-তে লেখা), `duf` (সুন্দর `df`)।

---

## 24.4 আধুনিক CLI প্রতিস্থাপন (Rust/Go যুগ)

| পুরনো | আধুনিক | কেন ভালো | Package |
|---|---|---|---|
| `grep -r` | **ripgrep** (`rg`) | অনেক দ্রুত, .gitignore মানে | `ripgrep` |
| `find` | **fd** | সহজ syntax: `fd nginx /etc`, `fd -e log -x gzip` | 🟠 `fd-find` (command `fdfind`) · 🔴 `fd-find` |
| `cat` | **bat** | syntax highlight, লাইন নম্বর, git diff | 🟠 `bat` (command `batcat`) · 🔴 `bat` |
| `ls` | **eza** | রঙ, icon, git status, tree | `eza` |
| `du` | **dust** | গাছ আকারে | `du-dust` / cargo |
| `top` | **btop** | — | `btop` |
| `ps` | **procs** | — | cargo |
| `dig` | **dog / doggo** | রঙিন | — |
| `man` | **tldr** | উদাহরণ | `tldr` / `tealdeer` |
| `cd` | **zoxide** (`z`) | ঘন ঘন যাওয়া folder মনে রাখে: `z nginx` | `zoxide` |
| `diff` | **delta** | git/diff সুন্দর | — |
| `sed` | **sd** | সহজ: `sd 'old' 'new' file` | — |

💡 Server-এ সব সময় এগুলো থাকবে না, তাই মূল tool (grep, find, sed) ভালো জানা আবশ্যক। এগুলো নিজের workstation ও jump host-এ রাখুন।

---

## 24.5 fzf: সবকিছুর জন্য fuzzy search ⭐

```bash
sudo apt install fzf    # 🔴 dnf install fzf
```

```bash
vim $(fzf)                                  # file খুঁজে খোলো
# shell integration চালু হলে:
Ctrl+R      → history fuzzy search (সাধারণ Ctrl+R-এর চেয়ে বহুগুণ ভালো) ⭐
Ctrl+T      → file নাম বসাও
Alt+C       → folder-এ cd
kill -9 **<Tab>                             # process বেছে নাও
ssh **<Tab>                                 # host বেছে নাও
journalctl -u $(systemctl list-units --type=service --no-legend | awk '{print $1}' | fzf)
```

চালু করা (bash): `eval "$(fzf --bash)"` `~/.bashrc`-এ।

---

## 24.6 jq ও yq: JSON/YAML-এর sed/awk

```bash
sudo apt install jq     # 🔴 dnf install jq
```

```bash
echo '{"name":"web01","ip":"10.0.0.5","tags":["prod","web"]}' | jq .            # সুন্দর করে
... | jq -r .name                           # web01  (-r = raw, quote ছাড়া)
... | jq '.tags[0]'                         # "prod"
curl -s https://api.github.com/repos/torvalds/linux | jq '{stars: .stargazers_count, lang: .language}'
ip -j addr | jq -r '.[] | "\(.ifname) \(.addr_info[0].local)"'      # ⭐ ip-এর JSON output
lsblk -J | jq '.blockdevices[].name'
jq '.items[] | select(.status=="failed") | .name' data.json        # filter
```

💡 অনেক আধুনিক command JSON দেয়: `ip -j`, `lsblk -J`, `journalctl -o json`, `ss` (নয়), `nmcli -t` (terse)। `jq` এগুলোকে script-এ নির্ভরযোগ্য করে।

`yq` (YAML): `yq '.network.ethernets' /etc/netplan/01-netcfg.yaml`।

---

## 24.7 Cockpit: Web UI দিয়ে server পরিচালনা

**কী:** Browser থেকে server: performance graph, log, service, storage (LVM, RAID), network, firewall, user, update, terminal, container (Podman), VM।

```bash
sudo dnf install cockpit        # 🔴 (RHEL-এ প্রায়ই আগে থেকেই)
sudo apt install cockpit        # 🟠
sudo systemctl enable --now cockpit.socket
sudo firewall-cmd --permanent --add-service=cockpit && sudo firewall-cmd --reload   # 🔴
# browser: https://SERVER_IP:9090  (system user দিয়ে login)
```

💡 নতুনদের জন্য শেখার দারুণ উপায়: Cockpit-এ কিছু করে terminal-এ দেখুন কী বদলাল। Production-এ port 9090 সীমিত রাখুন।

---

## 24.8 Ansible: শত server, এক command ⭐

**কী:** Agentless automation (শুধু SSH লাগে)। "কী অবস্থা চাই" YAML-এ লিখুন, Ansible সেটা বাস্তবায়ন করে। **Idempotent:** বারবার চালালেও একই ফল।

```bash
sudo apt install ansible        # 🔴 dnf install ansible-core
# বা: pipx install ansible
```

**Inventory** (`inventory.ini`):

```ini
[web]
web01 ansible_host=192.168.56.10
web02 ansible_host=192.168.56.11

[db]
db01 ansible_host=192.168.56.20

[all:vars]
ansible_user=rahim
```

**Ad-hoc command:**

```bash
ansible all -i inventory.ini -m ping
ansible web -i inventory.ini -a "uptime"
ansible web -i inventory.ini -b -m package -a "name=htop state=present"
#                             └─ -b = become (sudo)
```

**Playbook** (`web.yml`) — দুই distro-তেই চলে:

```yaml
- name: Web server setup
  hosts: web
  become: true
  tasks:
    - name: Install nginx
      ansible.builtin.package:          # apt/dnf নিজেই বেছে নেয়
        name: nginx
        state: present

    - name: Deploy index page
      ansible.builtin.copy:
        content: "Hello from {{ inventory_hostname }}\n"
        dest: /usr/share/nginx/html/index.html

    - name: Start and enable nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Open firewall (RHEL)
      ansible.posix.firewalld:
        service: http
        permanent: true
        immediate: true
        state: enabled
      when: ansible_os_family == "RedHat"

    - name: Open firewall (Ubuntu)
      community.general.ufw:
        rule: allow
        name: "Nginx Full"
      when: ansible_os_family == "Debian"
```

```bash
ansible-playbook -i inventory.ini web.yml --check --diff   # ⭐ dry-run, কী বদলাবে দেখাও
ansible-playbook -i inventory.ini web.yml
```

পরের ধাপ: role, variable, template (Jinja2), vault (গোপন তথ্য), Ansible Galaxy। RHEL পরিবেশে **RHCE** certification-এর মূল বিষয় Ansible।

---

## 24.9 Container: Podman ও Docker (admin-এর দৃষ্টিতে)

| | Docker | Podman |
|---|---|---|
| Daemon | dockerd (root) | daemonless ⭐ |
| Rootless | সম্ভব | default-এর মতো সহজ |
| Default কোথায় | Ubuntu-তে জনপ্রিয় | 🔴 RHEL-এ built-in (Docker নেই) |
| Command | `docker` | `podman` (প্রায় একই; `alias docker=podman`) |
| systemd integration | — | ⭐ Quadlet (`.container` file) |

```bash
podman run -d --name web -p 8080:80 docker.io/library/nginx:alpine
podman ps
podman logs -f web
podman exec -it web sh
podman stop web && podman rm web
podman images
```

### Quadlet: container-কে systemd service বানানো (আধুনিক উপায়)

`/etc/containers/systemd/web.container`:

```ini
[Container]
Image=docker.io/library/nginx:alpine
PublishPort=8080:80
Volume=/srv/web:/usr/share/nginx/html:Z

[Service]
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl start web          # web.service স্বয়ংক্রিয়ভাবে তৈরি
```

`:Z` = SELinux label ঠিক করে দাও (RHEL-এ volume mount-এ না দিলে Permission denied)।

---

## 24.10 আরও কিছু দরকারি tool (এক নজরে)

| Tool | কাজ | উদাহরণ |
|---|---|---|
| `watch` | command বারবার চালাও | `watch -n2 -d 'ss -s'` (`-d` = পরিবর্তন highlight) |
| `tree` | folder গাছ | `tree -L 2 /etc/nginx` |
| `rsync` | sync/backup | Module 19 |
| `nmap` | port/network scan (নিজের network-এ) | `nmap -sV 192.168.56.10` |
| `iperf3` | network throughput পরীক্ষা | server `iperf3 -s`, client `iperf3 -c host` |
| `mtr` | traceroute + ping | Module 15 |
| `lsof` | খোলা file/port | `lsof -i :80`, `lsof -u nginx` |
| `smartctl` | disk স্বাস্থ্য | `sudo smartctl -a /dev/sda` (`smartmontools`) |
| `stress-ng` | load test | `stress-ng --cpu 4 -t 60` |
| `pv` | pipe-এ progress bar | `pv big.sql.gz \| gunzip \| mysql db` |
| `entr` | file বদলালে command চালাও | `ls *.conf \| entr -r nginx -t` |
| `asciinema` | terminal session রেকর্ড | training/documentation |
| `etckeeper` | `/etc`-কে git-এ রাখে, প্রতিটা package install-এ commit ⭐ | `sudo etckeeper init` |
| `needrestart` / `dnf needs-restarting` | update-এর পরে কী restart লাগবে | Module 10 |
| `sos report` 🔴 | Red Hat support-এর জন্য পুরো diagnostic সংগ্রহ | `sudo sos report` |
| `lnav` | log navigator: অনেক log একসাথে, রঙিন, SQL query | `lnav /var/log/` |
| `Netdata` | real-time dashboard | Module 21 |
| **Webmin** | পুরনো web admin panel | (Cockpit বেশি আধুনিক) |

### etckeeper (পরিবর্তনের ইতিহাস) ⭐

```bash
sudo apt install etckeeper        # 🔴 dnf install etckeeper (EPEL) && sudo etckeeper init
cd /etc && sudo git log --oneline | head
sudo git diff HEAD~1              # শেষ পরিবর্তনে কী বদলেছে
```

"গতকাল কে কী config বদলাল?" — এক command-এ উত্তর।

---

## 24.11 আমার প্রস্তাবিত workstation setup

```bash
# 🟠 Ubuntu
sudo apt install -y tmux htop btop ncdu ripgrep fd-find bat fzf jq tree mtr-tiny \
     sysstat lnav shellcheck ansible cockpit tldr
# 🔴 Rocky/Alma
sudo dnf install -y epel-release && sudo dnf config-manager --set-enabled crb
sudo dnf install -y tmux htop btop ncdu ripgrep fd-find bat fzf jq tree mtr \
     sysstat lnav ShellCheck ansible-core cockpit
```

---

## ✅ Checkpoint

- [ ] tmux-এ session, detach/attach, pane, synchronize-panes
- [ ] htop/btop, ncdu দিয়ে দ্রুত সমস্যা দেখা
- [ ] rg, fd, bat, fzf দিয়ে দ্রুত কাজ
- [ ] jq দিয়ে `ip -j`/API output parse
- [ ] Cockpit চালু করে ব্যবহার
- [ ] Ansible inventory, ad-hoc, দুই distro-তে চলা playbook
- [ ] Podman container ও Quadlet

## 🧪 Practice

1. tmux-এ ৩টা pane খুলে একটায় `htop`, একটায় `tail -f` log, একটায় কাজ করুন। SSH কেটে দিয়ে আবার attach করুন।
2. `sudo ncdu -x /` দিয়ে সবচেয়ে বড় ৩টা folder খুঁজুন।
3. `ip -j addr | jq` দিয়ে শুধু interface নাম ও IPv4 বের করুন।
4. দুই VM-এ Cockpit চালু করে storage tab থেকে একটা LV বড় করুন, তারপর `lvs` দিয়ে যাচাই।
5. আপনার PC বা একটা VM থেকে Ansible দিয়ে দুই VM-এ উপরের `web.yml` চালান; দ্বিতীয়বার চালিয়ে দেখুন `changed=0`।
6. Rocky-তে Quadlet দিয়ে nginx container-কে systemd service বানিয়ে reboot-এর পরে চলছে কিনা দেখুন।
7. `etckeeper` চালু করে কোনো config বদলে `git diff` দেখুন।

---

[⬅ পূর্ববর্তী: Bash Scripting](23-bash-scripting-for-admins.md) | [Course home](README.md) | [পরবর্তী: Expert Path ও Cheat Sheet ➡](25-expert-path-and-cheatsheet.md)
