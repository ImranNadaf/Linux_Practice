# Linux Practice Log – Day 1

## 📌 Basic Commands

```bash
pwd
/home/ubuntu
```

```bash
ls -l
total 8
drwxrwxr-x 2 ubuntu ubuntu 4096 Sep  1 17:21 folder1
drwxrwxr-x 2 ubuntu ubuntu 4096 Sep  1 17:14 folder2
```

```bash
cd /tmp && pwd
/tmp
```

```bash
grep root /etc/passwd
root:x:0:0:root:/root:/bin/bash
```

---

## 🔹 File Permissions & Ownership

```bash
ls -l folder1/file1
-rw-rw-r-- 1 ubuntu ubuntu 68 Sep  1 17:00 folder1/file1
```

```bash
chmod 755 folder1/file1
ls -l folder1/file1
-rwxr-xr-x 1 ubuntu ubuntu 68 Sep  1 17:00 folder1/file1
```

```bash
sudo chown $USER:$USER folder1/file1
ls -l folder1/file1
-rwxr-xr-x 1 ubuntu ubuntu 68 Sep  1 17:00 folder1/file1
```

---

## 🔹 Vim Editor

```bash
vim --version
VIM - Vi IMproved 9.1 (2024 Jan 02, compiled Apr 01 2025)
Included patches: 1-16, 647, 678, 697
Compiled by team+vim@tracker.debian.org
Huge version without GUI. Features included (+) or not (-): ...
```

---

## 🔹 Umask

```bash
umask
0002
```

```bash
umask -S
u=rwx,g=rwx,o=rx
```

---

## 🔹 Service Lookup (`/etc/services`)

```bash
grep ssh /etc/services
ssh 22/tcp # SSH Remote Login Protocol
```

```bash
grep http /etc/services
http 80/tcp www # WorldWideWeb HTTP
https 443/tcp   # http protocol over TLS/SSL
https 443/udp   # HTTP/3
http-alt 8080/tcp webcache # WWW caching service
```

```bash
grep -v "#" /etc/services | wc -l
117
```

---

## ✅ Summary of Learnings Today
- Practiced navigation & file handling (`pwd`, `ls`, `cd`, `mv`).  
- Worked with file permissions (`chmod`, `chown`).  
- Checked Vim installation & features.  
- Understood default file creation permissions via `umask`.  
- Explored `/etc/services` to map service names → port numbers.
