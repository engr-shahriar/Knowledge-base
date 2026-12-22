# Module 36: Docker, Ansible, Backup ও Upgrade

[⬅ পূর্ববর্তী: Kamailio, rtpengine ও High Availability](35-kamailio-rtpengine-ha.md) | [Course home](README.md) | [পরবর্তী: Troubleshooting Playbook: সমস্যা → ধাপে ধাপে সমাধান ➡](37-troubleshooting-playbook.md)

**Level:** Expert · **সময়:** ৪–৫ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 36.1 তিনটা প্রশ্ন

1. Server এখনই পুড়ে গেলে **কত মিনিটে** ফিরবেন? (RTO)
2. **কতটা তথ্য** হারাবেন? (RPO)
3. শেষ কবে restore **পরীক্ষা** করেছেন?

---

## 36.2 Config Git-এ রাখুন ⭐

```bash
cd /etc/asterisk
sudo git init
printf '%s\n' 'keys/' '*.key' 'secrets.conf' | sudo tee .gitignore
sudo git add -A && sudo git commit -m "Working config"
```

Password আলাদা file-এ রেখে include করুন:

```ini
; pjsip.conf
#include secrets.conf        ; Git-এ যায় না
```

বদলের আগে-পরে: `git diff`, `git commit`। ভুল হলে `git checkout -- extensions.conf` তারপর `dialplan reload`। রাত ৩টায় এটাই জীবন বাঁচায়। (Git শিখতে: [Git course](../git-github/README.md))

---

## 36.3 Docker-এ Asterisk

| সুবিধা | সাবধান |
|---|---|
| একই image test ও production-এ | RTP-র হাজার port → `network_mode: host` ⭐ |
| Upgrade/rollback = image tag বদল | Data অবশ্যই volume-এ |
| CI-তে SIPp test সহজ | DAHDI card থাকলে না |

### Dockerfile (build ও call দিয়ে পরীক্ষিত)

```dockerfile
# ---- ধাপ ১: compile ----
FROM ubuntu:24.04 AS build
ARG AST_VERSION=22.12.0
RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential pkg-config ca-certificates curl bzip2 patch \
      libedit-dev libjansson-dev libxml2-dev libsqlite3-dev uuid-dev \
      libssl-dev libsrtp2-dev libcurl4-openssl-dev unixodbc-dev libopus-dev
WORKDIR /src
RUN curl -fsSL https://downloads.asterisk.org/pub/telephony/asterisk/releases/asterisk-${AST_VERSION}.tar.gz \
    | tar xz --strip-components=1
RUN ./configure --with-jansson-bundled=no --with-pjproject-bundled \
 && make menuselect.makeopts \
 && menuselect/menuselect --disable BUILD_NATIVE --enable res_config_odbc menuselect.makeopts \
 && make -j"$(nproc)" && make install DESTDIR=/out \
 && rm -rf /out/var/run

# ---- ধাপ ২: চালানোর ছোট image ----
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y --no-install-recommends \
      libedit2 libjansson4 libxml2 libsqlite3-0 libuuid1 libssl3t64 libsrtp2-1 \
      libcurl4t64 libodbc2 odbc-mariadb libopus0 ca-certificates tzdata \
 && rm -rf /var/lib/apt/lists/* \
 && useradd --system --uid 5060 --home-dir /var/lib/asterisk asterisk
COPY --from=build /out/ /
RUN ldconfig && mkdir -p /run/asterisk /var/lib/asterisk/astdb \
 && chown -R asterisk:asterisk /var/lib/asterisk /var/log/asterisk /var/spool/asterisk /run/asterisk
USER asterisk
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s \
  CMD asterisk -rx "core show uptime" || exit 1
ENTRYPOINT ["asterisk"]
CMD ["-f", "-vvv"]
```

| অংশ | কেন |
|---|---|
| দুই ধাপ (`AS build`) ⭐ | Compiler শেষ image-এ যায় না |
| `--disable BUILD_NATIVE` ⭐ | না দিলে অন্য CPU-তে `Illegal instruction` |
| `rm -rf /out/var/run` | `/var/run` আসলে `/run`-এর symlink; না মুছলে `COPY` ব্যর্থ হয় ("cannot copy to non-directory") |
| `USER asterisk` | root নয় |
| `HEALTHCHECK` | Asterisk আটকে গেলে `unhealthy` |

### compose.yml

```yaml
services:
  asterisk:
    build: .
    image: my-asterisk:22.12.0          # ⭐ latest নয়, নির্দিষ্ট tag
    network_mode: host                  # RTP-র জন্য
    restart: unless-stopped
    volumes:
      - ./etc:/etc/asterisk:ro
      - ast_db:/var/lib/asterisk/astdb  # AstDB: registration, নিজের data
      - ast_spool:/var/spool/asterisk   # voicemail, recording
      - ./log:/var/log/asterisk
    cap_drop: [ALL]
    stop_grace_period: 60s
    logging:
      driver: json-file
      options: { max-size: 50m, max-file: "5" }
volumes:
  ast_db: {}
  ast_spool: {}
```

⚠️ `etc/asterisk.conf`-এ AstDB-র জায়গা বদলাতে হবে, নইলে file-টা volume-এর বাইরে থেকে container-এর সঙ্গে মুছে যায়:

```ini
[directories]
astdbdir => /var/lib/asterisk/astdb
[options]
```

```bash
mkdir -p log && sudo chown 5060:5060 log         # container-এর user-এর uid 5060
docker compose up -d --build
docker compose ps                                # (healthy)?
docker compose exec asterisk asterisk -rvvv
docker compose logs -f --tail 50
```

⚠️ `rtp.conf`-এ অন্য কিছুর সঙ্গে না মেলা port range দিন; host network-এ সব ভাগাভাগি।

---

## 36.4 Ansible: ৫টা PBX একসাথে

`site.yml`:

```yaml
- hosts: pbx
  become: true
  serial: 1                    # একবারে একটা server
  roles: [asterisk]
```

`roles/asterisk/tasks/main.yml`:

```yaml
- name: Asterisk-এর config template বসাও
  ansible.builtin.template:
    src: "{{ item }}.j2"
    dest: "/etc/asterisk/{{ item }}"
    owner: root
    group: asterisk
    mode: "0640"
    backup: true
  loop: [pjsip.conf, extensions.conf, logger.conf, rtp.conf]
  notify: "reload {{ item }}"

- name: logrotate
  ansible.builtin.copy:
    src: asterisk.logrotate
    dest: /etc/logrotate.d/asterisk
    mode: "0644"

- name: Service চালু
  ansible.builtin.systemd_service:
    name: asterisk
    enabled: true
    state: started

- name: বাকি reload এখনই চালাও
  ansible.builtin.meta: flush_handlers

- name: সুস্থ আছে তো?
  ansible.builtin.command: asterisk -rx "pjsip show transports"
  register: tp
  changed_when: false
  failed_when: "'transport-udp' not in tp.stdout"
```

`roles/asterisk/handlers/main.yml`:

```yaml
- name: reload pjsip.conf
  ansible.builtin.command: asterisk -rx "module reload res_pjsip.so"
- name: reload extensions.conf
  ansible.builtin.command: asterisk -rx "dialplan reload"
- name: reload logger.conf
  ansible.builtin.command: asterisk -rx "logger reload"
- name: reload rtp.conf
  ansible.builtin.command: asterisk -rx "module reload res_rtp_asterisk.so"
```

| অংশ | মানে |
|---|---|
| `serial: 1` ⭐ | একটা শেষ হলে আরেকটা; সব একসাথে ভাঙে না |
| `backup: true` | পুরনো file-এর কপি রাখে |
| `notify` + handler | File সত্যিই বদলালে তবেই reload |
| `flush_handlers` | শেষে নয়, এখনই reload, যেন পরের পরীক্ষা অর্থপূর্ণ হয় |
| `failed_when` | Transport না থাকলে থামো, পরের server ছোঁবে না |

```bash
ansible-playbook -i inventory.ini site.yml --check --diff    # কী বদলাবে শুধু দেখাও ⭐
ansible-playbook -i inventory.ini site.yml --limit pbx1
```

Password-এর জন্য `ansible-vault`। (বিস্তারিত: [DevOps course](../devops/README.md))

---

## 36.5 Backup ⭐

| কী | কোথায় | কত ঘন |
|---|---|---|
| Config | `/etc/asterisk` | প্রতি বদলে (Git) + প্রতিদিন |
| AstDB | `/var/lib/asterisk/astdb.sqlite3` | প্রতিদিন |
| Database | MariaDB | প্রতিদিন + binlog |
| Voicemail, নিজের sound | `/var/spool/asterisk/voicemail`, `sounds/custom` | প্রতিদিন |
| Recording | আলাদা নীতি ([Module 13](13-call-recording-rotation-retention.md)) | |
| TLS key, fail2ban, nftables | `/etc` | প্রতিদিন |

`/usr/local/bin/pbx-backup.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 077                                       # backup-এ password আছে, শুধু root পড়বে
DEST=/var/backups/asterisk
D=$(date +%F_%H%M)
W=$(mktemp -d); trap 'rm -rf "$W"' EXIT
mkdir -p "$DEST"

cp -a /etc/asterisk "$W/etc-asterisk"
sqlite3 /var/lib/asterisk/astdb.sqlite3 ".backup '$W/astdb.sqlite3'"      # চলন্ত DB-র নিরাপদ কপি
[ -d /var/spool/asterisk/voicemail ] && cp -a /var/spool/asterisk/voicemail "$W/"
[ -d /var/lib/asterisk/sounds/custom ] && cp -a /var/lib/asterisk/sounds/custom "$W/sounds-custom"
mysqldump --single-transaction --routines asterisk | gzip > "$W/db.sql.gz"
asterisk -rx 'core show version' > "$W/VERSION"

tar -C "$W" -czf "$DEST/pbx-$D.tar.gz" .
tar -tzf "$DEST/pbx-$D.tar.gz" >/dev/null       # খোলা যায় তো?
find "$DEST" -name 'pbx-*.tar.gz' -mtime +30 -delete
rclone copy "$DEST/pbx-$D.tar.gz" offsite:pbx-backup/   # অন্য জায়গায় কপি
logger -t pbx-backup "OK pbx-$D.tar.gz"
```

| অংশ | কেন |
|---|---|
| `umask 077` | Backup-এ সব password আছে |
| `trap ... EXIT` | মাঝপথে ব্যর্থ হলেও অস্থায়ী folder মোছে |
| `sqlite3 ".backup"` ⭐ | চলন্ত DB `cp` করলে ভাঙা কপি হতে পারে (`apt install sqlite3`) |
| `--single-transaction` | InnoDB lock না করে একই মুহূর্তের কপি |

**৩-২-১ নিয়ম:** ৩ কপি, ২ ধরনের জায়গা, ১টা অন্য স্থানে। Off-site-এ যাওয়ার আগে encrypt (`rclone crypt`)।

### Restore মহড়া (প্রতি তিন মাসে)

```bash
sudo systemctl stop asterisk
sudo mkdir -p /tmp/r && sudo tar -C /tmp/r -xzf pbx-2026-12-22_0230.tar.gz
cat /tmp/r/VERSION                                    # একই major version install করুন
sudo rsync -a --delete /tmp/r/etc-asterisk/ /etc/asterisk/
sudo install -o asterisk -g asterisk -m 640 /tmp/r/astdb.sqlite3 /var/lib/asterisk/astdb.sqlite3
zcat /tmp/r/db.sql.gz | sudo mysql asterisk
sudo systemctl start asterisk
```

সময় মাপুন। ওটাই আপনার আসল RTO।

---

## 36.6 Upgrade: ভয় ছাড়া

| ধরন | উদাহরণ | ঝুঁকি |
|---|---|---|
| Patch/minor | 22.11 → 22.12 | কম; security fix হলে দ্রুত |
| Major | 20 → 22 → 24 | বেশি; আগে পড়া ও test |

### কোন version

| Version | ধরন | EOL |
|---|---|---|
| 20 | LTS (chan_sip-ওয়ালা শেষ) | ২০২৭-১০-১৯ |
| **22** | LTS ⭐ | ২০২৯-১০-১৬ |
| 23 | Standard | ২০২৭-১০-১৫ |
| **24** | LTS (নতুন) | ২০৩১-১০-১৫ |

### Major upgrade-এর checklist

- [ ] Source-এর `UPGRADE.txt` ও ChangeLog পড়েছি
- [ ] 21+-এ **chan_sip, Macro(), res_monitor, users.conf নেই**: `grep -rnE 'Macro\(|SIP/|Monitor\(' /etc/asterisk`
- [ ] `Queue()`-র argument বদলেছে (macro-র ঘর বাদ, [Module 12](12-queue-and-call-center.md))
- [ ] Test VM-এ একই config, [SIPp](31-sipp-load-testing.md) smoke test
- [ ] Backup + restore পরীক্ষিত
- [ ] Rollback পথ লেখা
- [ ] Realtime DB হলে `alembic upgrade head`

### Source থেকে minor upgrade

```bash
cd /usr/src && sudo tar xzf asterisk-22.12.0.tar.gz && cd asterisk-22.12.0
sudo cp ../asterisk-22.11.0/menuselect.makeopts .          # আগের বাছাই রাখো
sudo ./configure --with-pjproject-bundled && sudo make -j"$(nproc)"      # চলন্ত PBX-এর ক্ষতি নেই
sudo tar czf /root/ast-modules-old.tgz /usr/lib/asterisk /usr/sbin/asterisk   # rollback-এর জন্য ⭐
sudo asterisk -rx 'core stop gracefully'                  # চলমান call শেষ হলে থামো
sudo make install && sudo ldconfig                        # ⚠️ make samples নয়: আপনার config মুছে যাবে
sudo systemctl start asterisk
sudo asterisk -rx 'core show version'
```

🔴 RHEL-এ module path `/usr/lib64/asterisk`।

| `core stop` ধরন | আচরণ |
|---|---|
| `now` | সব call কেটে এখনই |
| `gracefully` | নতুন call নেয় না, পুরনো শেষ হলে থামে |
| `when convenient` | নতুন call-ও নেয়, শূন্য হলে থামে |

### "module version mismatch"

পুরনো `.so` থেকে গেছে: `sudo rm -rf /usr/lib/asterisk/modules/*` করে আবার `make install` (তৃতীয় পক্ষের codec আলাদা করে রেখে)।

---

## 36.7 Runbook: server পুড়ে গেছে

```
০ min    অবস্থা জানান: "PBX down, নম্বর X-এ forward করা হয়েছে"
৫ min    Provider panel থেকে DID মোবাইলে forward ⭐ (আগে থেকে login জানা থাকুক)
১০ min   নতুন VM (template/Ansible) → Asterisk একই version
২৫ min   Backup restore (36.5)
৩৫ min   IP/DNS বদল, provider-কে নতুন IP, firewall, certificate
৪০ min   Checklist: register, internal, outgoing, incoming, IVR, recording
৫০ min   Forward তুলে নিন, ঘটনার বিবরণ লিখুন
```

এটা **কাগজে ছাপিয়ে** রাখুন। Server পুড়লে তাতে রাখা document-ও পুড়বে।

---

## 36.8 Troubleshooting

| লক্ষণ | কারণ |
|---|---|
| Container-এ এক পাশের কণ্ঠ | `ports:` দিয়ে RTP map; `network_mode: host` |
| `Unable to open AstDB` | Volume-এর মালিক root; image-এ folder-টা `asterisk`-এর হতে হবে |
| Restart-এ registration হারায় | AstDB volume-এ নেই |
| Upgrade-এর পর module নেই | `menuselect.makeopts` কপি হয়নি; dev library নেই |
| `Illegal instruction` | `BUILD_NATIVE` |

---

## ✅ Checkpoint

- [ ] `/etc/asterisk` Git-এ, password বাদে
- [ ] Backup প্রতিদিন, off-site, **restore পরীক্ষিত**
- [ ] Rollback জানি
- [ ] Runbook ছাপানো

## 🧪 Practice

1. Docker image বানিয়ে `compose up`, SIPp দিয়ে call করুন, container মুছে আবার তুলে দেখুন AstDB আছে কিনা।
2. নতুন VM-এ শুধু backup file থেকে PBX দাঁড় করান, সময় মাপুন।
3. Patch upgrade করুন, তারপর ইচ্ছা করে rollback।

---

[⬅ পূর্ববর্তী: Kamailio, rtpengine ও High Availability](35-kamailio-rtpengine-ha.md) | [Course home](README.md) | [পরবর্তী: Troubleshooting Playbook: সমস্যা → ধাপে ধাপে সমাধান ➡](37-troubleshooting-playbook.md)
