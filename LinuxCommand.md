# Linux Commands Reference

## Basic Linux Commands

- `ls` — List files and directories
- `cd <directory>` — Change current directory
- `pwd` — Show current directory path
- `mkdir <name>` — Create a new directory
- `rm <file>` — Remove/delete a file
- `rm -r <directory>` — Remove a directory and its contents
- `cp <source> <destination>` — Copy files or directories
- `mv <source> <destination>` — Move or rename files/directories
- `sudo apt update` — Update package lists
- `sudo apt upgrade` — Upgrade installed packages
- `cat <file>` — Display contents of a file
- `tail -f <file>` — View live log output
- `chmod` — Change file/directory permissions
- `chown` — Change file/directory owner
- `scp <file> user@host:path` — Securely copy file between local and remote machines
- `ssh user@host` — Secure shell login to remote machine
- `rsync` — Sync files/directories locally or remotely
- `df -h` — Show disk space usage in human-readable format
- `du -sh <directory>` — Show size of a directory or file
- `ps aux` — Show running processes
- `kill <PID>` — Terminate a process by its process ID
- `systemctl status <service>` — Check status of a systemd service
- `systemctl start <service>` — Start a systemd service
- `systemctl stop <service>` — Stop a systemd service
- `journalctl -xe` — View system logs with extra details
- `wget <url>` — Download files from the internet
- `curl <url>` — Transfer data from or to a server

## Networking Commands

- `ip addr` or `ifconfig` — Show network interfaces and IP addresses
- `netstat -tulnp` — Check active network connections and listening ports
- `sudo ufw status` — View firewall (UFW) status
- `sudo ufw status verbose` — View detailed firewall status
- `sudo ufw enable` — Enable UFW firewall
- `sudo ufw allow <port/service>` — Allow specific ports or services through firewall
