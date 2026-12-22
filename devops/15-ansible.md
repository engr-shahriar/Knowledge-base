# Module 15: Ansible (Configuration Management)

[⬅ পূর্ববর্তী: Terraform](14-terraform.md) | [Course home](README.md) | [পরবর্তী: Kubernetes Basics ➡](16-kubernetes-basics.md)

**Level:** Intermediate · **সময়:** ৩.৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 15.1 Terraform থাকতে Ansible কেন?

| | Terraform | Ansible |
|---|---|---|
| মূল কাজ | Infrastructure **তৈরি** (server, network, database) | Server-এর **ভেতরে** configure (package, file, service, user) |
| উপমা | বাড়ি বানানো | বাড়ির ভেতর সাজানো: ফার্নিচার, বিদ্যুৎ সংযোগ |
| ধরন | Declarative, state file রাখে | মূলত declarative task, state file নেই |

সাধারণ জুটি: **Terraform দিয়ে ১০টা server বানাও → Ansible দিয়ে সবগুলোতে Nginx, user, firewall, app বসাও।**

💡 Container/Kubernetes যুগে Ansible-এর কাজ কমেছে (image-এর ভেতরেই সব থাকে), কিন্তু VM, on-prem server, network device, database server, Kubernetes node প্রস্তুত করা, আর এককালীন operational কাজে (সব server-এ patch) এখনো খুব জনপ্রিয়।

### Ansible কেন জনপ্রিয়

- **Agentless:** Server-এ কিছু install করতে হয় না। শুধু SSH আর Python লাগে।
- **YAML:** পড়তে প্রায় ইংরেজির মতো।
- **Idempotent:** একই playbook ১০০ বার চালালেও ফল একই। Nginx install করা থাকলে আবার করবে না।

বিকল্প: Puppet, Chef (agent-ভিত্তিক, পুরনো enterprise), SaltStack।

---

## 15.2 Install ও lab setup

```bash
sudo apt install -y pipx && pipx ensurepath
pipx install --include-deps ansible
ansible --version
```

Windows-এ Ansible control node হিসেবে চলে না: **WSL2**-এ install করুন। (Windows server-কে Ansible দিয়ে manage করা যায়, WinRM/SSH দিয়ে।)

### Lab server

Terraform দিয়ে ২টা EC2 বানান (Module 14), অথবা local-এ Docker দিয়ে SSH server-ওয়ালা container, অথবা Multipass/Vagrant VM। এই module-এ ধরে নিচ্ছি দুটো Ubuntu server আছে, SSH key দিয়ে ঢোকা যায়।

---

## 15.3 Inventory: কোন কোন server?

`inventory.ini`:

```ini
[web]
web1 ansible_host=203.0.113.11
web2 ansible_host=203.0.113.12

[db]
db1 ansible_host=203.0.113.21

[prod:children]          # group-এর group
web
db

[all:vars]               # সব server-এর জন্য variable
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/lab-key.pem
```

YAML format-এও লেখা যায় (`inventory.yaml`)। Cloud-এ server আসা-যাওয়া করলে **dynamic inventory** (যেমন `amazon.aws.aws_ec2` plugin) tag দেখে নিজে নিজে তালিকা বানায়।

`ansible.cfg` (project folder-এ):

```ini
[defaults]
inventory = inventory.ini
host_key_checking = False     # lab-এর জন্য; production-এ known_hosts ঠিকমতো রাখুন
```

---

## 15.4 Ad-hoc command: দ্রুত একবারের কাজ

```bash
ansible all -m ping                          # সব server-এ সংযোগ পরীক্ষা (ICMP না, SSH+Python)
ansible web -a "uptime"                      # -a = command চালাও
ansible web -m apt -a "name=htop state=present" --become   # --become = sudo
ansible all -m shell -a "df -h / | tail -1"
ansible db -m service -a "name=postgresql state=restarted" --become
ansible all -m setup -a "filter=ansible_distribution*"     # server-এর তথ্য (facts)
```

| অংশ | মানে |
|---|---|
| `all` / `web` | কোন host বা group-এ |
| `-m` | Module (কোন কাজের tool) |
| `-a` | Module-এর argument |
| `--become` / `-b` | sudo হয়ে চালাও |

Output-এ রঙ: **সবুজ** = কিছু বদলায়নি (আগেই ঠিক ছিল), **হলুদ** = বদলেছে (changed), **লাল** = failed।

---

## 15.5 Playbook: রেসিপি লেখা

`webserver.yml`:

```yaml
---
- name: Web server setup
  hosts: web                       # কোন group-এ
  become: true                     # সব task sudo দিয়ে
  vars:
    site_name: myshop
    app_port: 8000

  tasks:
    - name: Nginx install
      ansible.builtin.apt:
        name: nginx
        state: present             # present = থাকতে হবে, absent = থাকবে না, latest = সর্বশেষ
        update_cache: true

    - name: Site folder বানাও
      ansible.builtin.file:
        path: "/var/www/{{ site_name }}"
        state: directory
        owner: www-data
        mode: "0755"

    - name: Home page copy
      ansible.builtin.copy:
        content: "<h1>{{ site_name }} on {{ inventory_hostname }}</h1>\n"
        dest: "/var/www/{{ site_name }}/index.html"

    - name: Nginx config template থেকে
      ansible.builtin.template:
        src: templates/site.conf.j2
        dest: "/etc/nginx/sites-available/{{ site_name }}"
      notify: Reload nginx         # বদলালে শেষে handler চালাও

    - name: Site চালু (symlink)
      ansible.builtin.file:
        src: "/etc/nginx/sites-available/{{ site_name }}"
        dest: "/etc/nginx/sites-enabled/{{ site_name }}"
        state: link
      notify: Reload nginx

    - name: Nginx চালু ও boot-এ enable
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

`templates/site.conf.j2` (**Jinja2** template, `{{ }}` এর ভেতরে variable বসবে):

```nginx
server {
    listen 80;
    server_name _;
    root /var/www/{{ site_name }};
    location /api/ {
        proxy_pass http://127.0.0.1:{{ app_port }};
    }
}
```

### চালানো

```bash
ansible-playbook webserver.yml --syntax-check    # syntax পরীক্ষা
ansible-playbook webserver.yml --check --diff    # dry run: কী বদলাবে দেখাও, কিছুই করবে না
ansible-playbook webserver.yml                   # আসলে চালাও
ansible-playbook webserver.yml --limit web1      # শুধু একটা server-এ
ansible-playbook webserver.yml -v                # বিস্তারিত (-vvv আরও বেশি)
```

শেষে **PLAY RECAP**:
```
web1 : ok=7  changed=5  unreachable=0  failed=0
web2 : ok=7  changed=5  unreachable=0  failed=0
```

আবার চালান: এবার `changed=0`। এটাই **idempotency** এর প্রমাণ।

### Handler কেন?

Config ৫ বার বদলালেও Nginx একবারই reload হবে, আর config না বদলালে একবারও না। Handler play-এর শেষে চলে, শুধু যদি `notify` করা task `changed` হয়।

---

## 15.6 সবচেয়ে দরকারি module

| Module | কাজ | উদাহরণ |
|---|---|---|
| `apt` / `dnf` / `package` | Package | `name: [git, curl] state: present` |
| `service` / `systemd` | Service | `name: nginx state: restarted` |
| `copy` | File পাঠানো | `src: app.conf dest: /etc/app/` |
| `template` | Jinja2 থেকে file | উপরে দেখুন |
| `file` | Folder, permission, link | `state: directory mode: "0750"` |
| `lineinfile` | File-এ একটা লাইন নিশ্চিত করা | `PermitRootLogin no` |
| `user` / `group` | User | `name: deploy groups: sudo append: true` |
| `authorized_key` | SSH public key বসানো | |
| `git` | Repo clone/update | |
| `command` / `shell` | কাঁচা command (শেষ উপায়, idempotent না) | |
| `uri` | HTTP request (health check) | |
| `docker_container` (community.docker) | Container চালানো | |

```yaml
- name: SSH-এ root login বন্ধ
  ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?PermitRootLogin'
    line: 'PermitRootLogin no'
  notify: Restart ssh
```

💡 `command`/`shell` এড়িয়ে চলুন, কারণ Ansible জানে না সেগুলো কিছু বদলেছে কিনা। ব্যবহার করতেই হলে `creates:` বা `changed_when:` দিয়ে idempotent বানান।

---

## 15.7 Variable, loop, শর্ত, facts

```yaml
  vars:
    packages: [git, curl, htop, jq]
    users:
      - { name: rahim, shell: /bin/bash }
      - { name: karim, shell: /bin/zsh }

  tasks:
    - name: অনেক package একসাথে
      ansible.builtin.apt:
        name: "{{ packages }}"
        state: present

    - name: অনেক user (loop)
      ansible.builtin.user:
        name: "{{ item.name }}"
        shell: "{{ item.shell }}"
      loop: "{{ users }}"

    - name: শুধু Ubuntu-তে (শর্ত + facts)
      ansible.builtin.debug:
        msg: "এটা {{ ansible_distribution }} {{ ansible_distribution_version }}"
      when: ansible_distribution == "Ubuntu"

    - name: Command-এর ফল ধরে রাখা
      ansible.builtin.command: nginx -v
      register: nginx_ver
      changed_when: false
    - ansible.builtin.debug:
        var: nginx_ver.stderr
```

**Facts** = Ansible প্রতিটি server থেকে নিজে নিজে সংগ্রহ করা তথ্য (OS, IP, memory, CPU)। `ansible web1 -m setup` দিয়ে সব দেখুন।

### Variable কোথায় রাখবেন

```
project/
├── inventory.ini
├── group_vars/
│   ├── all.yml          ◀ সব server
│   ├── web.yml          ◀ web group
│   └── prod.yml
├── host_vars/
│   └── db1.yml          ◀ শুধু db1
└── site.yml
```

---

## 15.8 Role: সংগঠিত, পুনর্ব্যবহারযোগ্য

বড় playbook-কে **role**-এ ভাগ করুন (Terraform module-এর মতো)।

```bash
ansible-galaxy init roles/nginx
```

```
roles/nginx/
├── tasks/main.yml       ◀ task
├── handlers/main.yml
├── templates/site.conf.j2
├── files/
├── vars/main.yml        ◀ উচ্চ অগ্রাধিকারের variable
├── defaults/main.yml    ◀ default (সহজে override হয়)
└── meta/main.yml        ◀ dependency
```

`site.yml`:

```yaml
- hosts: all
  become: true
  roles:
    - common          # সব server-এ: user, ssh hardening, ntp
- hosts: web
  become: true
  roles:
    - nginx
    - app
- hosts: db
  become: true
  roles:
    - postgres
```

**Ansible Galaxy** থেকে community role ও **collection** (module-এর প্যাকেট):

```bash
ansible-galaxy collection install community.docker amazon.aws
ansible-galaxy role install geerlingguy.docker
```

`requirements.yml`-এ তালিকা রেখে `ansible-galaxy install -r requirements.yml`।

---

## 15.9 Ansible Vault: secret encrypt করা

```bash
ansible-vault create group_vars/prod/vault.yml     # নতুন encrypted file
ansible-vault edit group_vars/prod/vault.yml
ansible-vault encrypt secrets.yml                  # বিদ্যমান file encrypt
ansible-vault view secrets.yml
ansible-playbook site.yml --ask-vault-pass         # চালানোর সময় password চাইবে
ansible-playbook site.yml --vault-password-file ~/.vault_pass   # CI-তে
```

Encrypted file Git-এ রাখা নিরাপদ (দেখতে `$ANSIBLE_VAULT;1.1;AES256...`)। নিয়ম: vault variable-এর নাম `vault_` দিয়ে শুরু করুন, আর সাধারণ variable থেকে refer করুন: `db_password: "{{ vault_db_password }}"`।

---

## 15.10 সম্পূর্ণ উদাহরণ: Rolling deploy

```yaml
- name: App deploy, একবারে একটা server (zero downtime)
  hosts: web
  become: true
  serial: 1                              # একসাথে একটা server
  max_fail_percentage: 0                 # একটাও fail করলে বাকিগুলোতে থামো

  tasks:
    - name: নতুন version নামাও
      ansible.builtin.git:
        repo: https://github.com/myorg/shop-api.git
        dest: /opt/shop-api
        version: "{{ app_version }}"
      notify: Restart app

    - name: Handler এখনই চালাও
      ansible.builtin.meta: flush_handlers

    - name: Health check পাস না করা পর্যন্ত অপেক্ষা
      ansible.builtin.uri:
        url: "http://localhost:8000/health"
        status_code: 200
      register: health
      retries: 10
      delay: 3
      until: health.status == 200

  handlers:
    - name: Restart app
      ansible.builtin.systemd:
        name: shop-api
        state: restarted
```

```bash
ansible-playbook deploy.yml -e app_version=v1.4.2    # -e = extra variable
```

`serial: 1` থাকায় web1 update + health check সফল হলে তবেই web2। কোনোটা fail করলে থেমে যায়, বাকিগুলো পুরনো version-এ চলতে থাকে।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] Terraform ও Ansible-এর ভূমিকা আলাদা করে বলতে
- [ ] Inventory, group ও `ansible.cfg` লিখতে
- [ ] Ad-hoc command দিয়ে সব server-এ দ্রুত কাজ করতে
- [ ] Task, handler, template সহ playbook লিখে `--check --diff` দিয়ে পরীক্ষা করতে
- [ ] Idempotency ব্যাখ্যা করতে ও প্রমাণ দেখাতে
- [ ] Variable, loop, `when`, `register`, facts ব্যবহার করতে
- [ ] Role বানাতে ও Galaxy থেকে আনতে
- [ ] Vault দিয়ে secret রাখতে
- [ ] `serial` দিয়ে rolling deploy করতে

## 🧪 Practice

1. দুটো server-এ `ansible all -m ping` সফল করুন।
2. `webserver.yml` চালান, দুবার চালিয়ে `changed=0` নিশ্চিত করুন।
3. একটা `common` role বানান: `deploy` user, তার SSH key, `PermitRootLogin no`, `ufw` চালু (SSH ও HTTP খোলা)।
4. DB password vault-এ রেখে template দিয়ে `/etc/myapp/config.env`-এ বসান।
5. চ্যালেঞ্জ: Terraform output থেকে IP নিয়ে নিজে নিজে inventory বানান (`terraform output -json` + ছোট script), তারপর এক command-এ "বানাও + configure করো" pipeline লিখুন।

---

[⬅ পূর্ববর্তী: Terraform](14-terraform.md) | [Course home](README.md) | [পরবর্তী: Kubernetes Basics ➡](16-kubernetes-basics.md)
