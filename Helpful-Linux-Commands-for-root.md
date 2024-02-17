The following is a list of helpful linux commands for anyone with root access to the server.

- `cat /etc/passwd` - list all users
- `cat /etc/group` - list all groups
- `apt autoremove` - remove unused packages
- `supervisorctl status csss-site` - check whether the website is currently running
- `supervisorctl restart csss-site`
- `systemctl --type=service --state=running`
- `journalctl` - see logs from any systemd service
- `systemctl restart nginx`
- `su - csss-site` - change to the csss-site user 