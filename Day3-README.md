# Day 3 — Networking Fundamentals & Troubleshooting

## 📚 Topics Learned
- Understood the difference between **OSI and TCP/IP models** and their layers.
- Learned about **IP addressing** and basics of **subnetting**.
- Studied **ports & protocols** (TCP/UDP, HTTP, HTTPS).
- Explored **DNS concepts** and common record types (A, AAAA, CNAME, MX, NS).
- Practiced **connectivity tools**: `ping`, `traceroute`, `mtr`.
- Worked with **application tools**: `curl`, `wget`.
- Used **DNS tools**: `dig`, `nslookup`.
- Tested ports with `nc` (netcat) and `telnet`.
- Explored **socket/listening tools**: `ss`, `netstat`, `lsof -i`.
- Configured **firewall basics with UFW** to allow specific ports.

---

## 🖥️ Commands Practiced

### 🔹 Connectivity
```bash
ping -c 4 google.com
traceroute google.com
mtr -c 20 -r google.com
```

### 🔹 DNS Lookups
```bash
dig A google.com +short
dig MX google.com +short
nslookup google.com
```

### 🔹 HTTP Tools
```bash
curl -I https://example.com
wget --spider -S https://example.com
```

### 🔹 Port Testing
```bash
nc -zv google.com 80
nc -zv google.com 443
```

### 🔹 Socket & Listening Tools
```bash
ss -tuln
sudo lsof -i :22
```

### 🔹 Firewall Setup (UFW)
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from <MY_IP>/32 to any port 22 proto tcp comment 'ssh-from-my-ip'
sudo ufw allow 80/tcp comment 'allow-http'
sudo ufw allow 443/tcp comment 'allow-https'
sudo ufw enable
sudo ufw status numbered
```

Example output:
```
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    <MY_IP>              # ssh-from-my-ip
[ 2] 80/tcp                     ALLOW IN    Anywhere             # allow-http
[ 3] 443/tcp                    ALLOW IN    Anywhere             # allow-https
```

---

## 🧪 Mini Lab — Simulating an Outage

1. Verified connectivity with:
   ```bash
   curl -I http://example.com
   ```

2. Blocked HTTP port:
   ```bash
   sudo ufw deny 80/tcp comment 'block-http-test'
   ```

3. Retested with curl (failed as expected).

4. Removed block and restored access:
   ```bash
   sudo ufw delete deny 80/tcp
   ```

5. Confirmed with curl again (success).

---

## 📝 Homework — Debugging an Outage

**Scenario:** Web application is unreachable.

**Steps taken:**
1. Checked basic connectivity with `ping` — host was reachable.  
2. Ran `traceroute` to verify packet path.  
3. Tested DNS resolution with `dig` — confirmed domain mapped to IP.  
4. Tried fetching headers with `curl -I` — connection failed.  
5. Inspected firewall rules with `sudo ufw status` — port 80 was blocked.  
6. Removed the deny rule (`sudo ufw delete deny 80/tcp`).  
7. Retested with `curl` — connection restored.  

✅ Outage successfully debugged and resolved.

---

## ✔️ Day 3 Completed
- Theory (OSI, IP, Ports, DNS) ✅
- Troubleshooting tools ✅
- Firewall configuration ✅
- Mini Lab ✅
- Homework (Outage debugging doc) ✅
