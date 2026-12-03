# 01 - Linux Fundamentals

## File system & navigation
| Command | Purpose |
|---|---|
| `pwd` | Show current directory |
| `ls -la` | List files with permissions and hidden files |
| `cd /path` | Change directory |
| `mkdir lab && touch notes.txt` | Create directory and file |
| `cp`, `mv`, `rm` | Copy, move, delete |
| `cat`, `less`, `head`, `tail -f` | View files / follow logs |
| `find / -name "*.conf" 2>/dev/null` | Search files |
| `grep -ri "password" /etc 2>/dev/null` | Search text |

Key directories: `/etc` (config), `/var/log` (logs), `/home` (users), `/tmp`, `/bin`, `/usr`, `/root`.

## Permissions
`ls -l` output: `-rwxr-xr--  1 user group ...`
- r=4, w=2, x=1 -> `chmod 754 file` = owner rwx, group r-x, others r--
- `chown user:group file` changes ownership
- Special bits: SUID (`chmod u+s`), SGID, sticky bit (`/tmp`)
- Find SUID files (security check): `find / -perm -4000 2>/dev/null`

## Users & groups
```bash
whoami; id
sudo adduser testuser
sudo usermod -aG sudo testuser
cat /etc/passwd      # user accounts
sudo cat /etc/shadow # password hashes (root only)
groups testuser
```

## Processes
```bash
ps aux
top / htop
kill -9 <PID>
systemctl status ssh
ss -tulnp            # listening ports
```

## Security basics
- Principle of least privilege; avoid using root
- Keep system updated: `sudo apt update && sudo apt upgrade`
- Firewall: `sudo ufw enable`, `sudo ufw allow 22/tcp`, `sudo ufw status`
- SSH hardening: disable root login, use key-based auth (`/etc/ssh/sshd_config`)
- Check logins: `last`, `lastb`, `/var/log/auth.log`

## Practice log (fill in)
- [ ] Created test user and changed permissions - screenshot: `screenshots/01-permissions.png`
- [ ] Listed running processes and open ports - screenshot: `screenshots/01-processes.png`
