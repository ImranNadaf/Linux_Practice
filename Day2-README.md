# Day 2 — SSH, Users, Package Management, Cron & Systemd Timers  

## 🔑 SSH Key-based Authentication  
```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/test_key
ls -l ~/.ssh/test_key*
```
Output:  
```
-rw------- 1 ubuntu ubuntu 3389 Sep  3 05:09 /home/ubuntu/.ssh/test_key
-rw-r----- 1 ubuntu ubuntu  749 Sep  3 05:09 /home/ubuntu/.ssh/test_key.pub
```

Added the public key to `authorized_keys`:  
```bash
cat ~/.ssh/test_key.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
chmod 700 ~/.ssh
```

Created another user `test` and generated keys:  
```bash
sudo mkdir /home/test
sudo chown test:test /home/test
su - test
ssh-keygen -t rsa -b 4096
```

---

## 📦 Package Management (apt basics)  
```bash
sudo apt update
sudo apt upgrade
sudo apt install <package-name>
```
Learnt the basics of package handling using `apt`.  

---

## ⏰ Cron Job — Log Rotation  
Created sample log file:  
```bash
echo "My app is running at $(date)" >> /home/ubuntu/myapp.log
crontab -e
```

Cron job rotates logs into timestamped files.  
```bash
ls -l /home/ubuntu/myapp.log*
```
Output shows rotated logs:  
```
-rw-rw-r-- 1 ubuntu ubuntu   0 Sep  3 05:41 /home/ubuntu/myapp.log
-rw-rw---- 1 ubuntu ubuntu  50 Sep  3 05:32 /home/ubuntu/myapp.log.1756877701
...
```

---

## ⚙️ Systemd Timer — Hello World Service  
Script:  
```bash
cat > /home/ubuntu/hello.sh <<'EOF'
#!/usr/bin/env bash
echo "Hello from systemd at $(date)" >> /home/ubuntu/hello.log
EOF
chmod +x /home/ubuntu/hello.sh
```

Service unit:  
```ini
# /etc/systemd/system/hello.service
[Unit]
Description=Append hello line to /home/ubuntu/hello.log

[Service]
Type=oneshot
User=ubuntu
Group=ubuntu
ExecStart=/home/ubuntu/hello.sh
```

Timer unit:  
```ini
# /etc/systemd/system/hello.timer
[Unit]
Description=Run hello.service every minute

[Timer]
OnBootSec=1min
OnUnitActiveSec=1min
Persistent=true
Unit=hello.service

[Install]
WantedBy=timers.target
```

Enable and check logs:  
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hello.timer
journalctl -u hello.service --since "5 minutes ago"
tail -n 10 /home/ubuntu/hello.log
```

Output:  
```
Hello from systemd at Wed Sep  3 05:48:28 UTC 2025
Hello from systemd at Wed Sep  3 05:49:36 UTC 2025
```

---

## 📝 Homework — Archive Logs with One-Liner Script  
Script:  
```bash
sudo tee /usr/local/bin/archive-myapp-logs.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

LOG_DIR="/var/log/myapp"
ARCHIVE_DIR="/var/log/myapp-archives"
mkdir -p "$ARCHIVE_DIR"
shopt -s nullglob
files=( "$LOG_DIR"/*.log )

if [ ${#files[@]} -eq 0 ]; then
  echo "No log files to archive in $LOG_DIR" >&2
  exit 0
fi

tar -czf "$ARCHIVE_DIR/myapp-$(date +%F).tar.gz" "${files[@]}"
find "$ARCHIVE_DIR" -type f -name 'myapp-*.tar.gz' -mtime +30 -delete
EOF
sudo chmod 755 /usr/local/bin/archive-myapp-logs.sh
```

Test run:  
```bash
sudo mkdir -p /var/log/myapp
echo "Log entry 1 at $(date)" | sudo tee -a /var/log/myapp/app.log
echo "Log entry 2 at $(date)" | sudo tee -a /var/log/myapp/error.log

sudo /usr/local/bin/archive-myapp-logs.sh
ls -l /var/log/myapp-archives
```

Output:  
```
-rw-r--r-- 1 root root 194 Sep  3 05:56 myapp-2025-09-03.tar.gz
```

---

✅ **Completed Day 2 Tasks:**  
- SSH fundamentals + config  
- SSH key-based authentication (partially tested)  
- Package management with apt  
- Cron job for log rotation  
- Systemd service + timer  
- Homework: archive logs script  
