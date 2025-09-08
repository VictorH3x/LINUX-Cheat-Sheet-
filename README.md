# LINUX-Cheat-Sheet-
Cheatsheet of most used linux comands 
# Linux Command Line Cheat Sheet

---

### File & Directory Navigation

| Command | Description | Example |
| :--- | :--- | :--- |
| `pwd` | Print Working Directory (show your current location). | `pwd` |
| `ls` | List files and directories in the current location. | `ls -la` (list all files, including hidden, in long format) |
| `cd` | Change Directory. | `cd /var/log` (go to `/var/log`) |
| `cd ..` | Go up one directory level. | `cd ..` |
| `cd ~` or `cd`| Go to your home directory. | `cd ~` |

---

### File & Directory Management

| Command | Description | Example |
| :--- | :--- | :--- |
| `touch <file>` | Create an empty file or update its timestamp. | `touch newfile.txt` |
| `mkdir <dir>` | Create a new directory. | `mkdir new_folder` |
| `mkdir -p <path>` | Create nested directories in a path. | `mkdir -p project/src/main` |
| `cp <source> <dest>` | Copy a file or directory. | `cp file.txt backup.txt` |
| `cp -r <dir> <dest>` | Copy a directory recursively. | `cp -r /home/user/photos /mnt/backup` |
| `mv <source> <dest>`| Move or rename a file or directory. | `mv old_name.txt new_name.txt` (rename) |
| `rm <file>` | Remove a file. | `rm temp_file.log` |
| `rm -r <dir>` | Remove a directory and its contents. | `rm -r old_project` |
| `rm -rf <dir>` | **(DANGEROUS)** Forcefully remove a directory without prompting. **Use with extreme caution.** | `rm -rf /tmp/stuff` |
| `ln -s <target> <link>` | Create a symbolic (soft) link. | `ln -s /var/log/nginx.log access_log` |

---

### Viewing Files

| Command | Description | Example |
| :--- | :--- | :--- |
| `cat <file>` | Print the entire content of a file to the screen. | `cat config.yml` |
| `less <file>` | View file content one page at a time. (Use arrow keys, 'q' to quit). | `less very_long_file.log` |
| `more <file>` | A more basic pager than `less`. | `more old_script.sh` |
| `head <file>` | Show the first 10 lines of a file. | `head -n 20 error.log` (show first 20 lines) |
| `tail <file>` | Show the last 10 lines of a file. | `tail -n 50 access.log` (show last 50 lines) |
| `tail -f <file>` | Follow a file in real-time, showing new lines as they are added. | `tail -f /var/log/syslog` |

---

### Searching

| Command | Description | Example |
| :--- | :--- | :--- |
| `grep <pattern> <file>` | Search for a pattern within a file. | `grep "error" application.log` |
| `grep -r <pattern> <dir>` | Search recursively for a pattern in a directory. | `grep -r "API_KEY" /etc/` |
| `find <dir> -name <pattern>` | Find files and directories by name. | `find . -name "*.py"` (find all python files in current dir) |
| `find <dir> -type f` | Find only files. | `find /home/user -type f -size +10M` (find files > 10MB) |

---

### Permissions

*Permissions are structured as `User`, `Group`, `Other`. `r` (read) = 4, `w` (write) = 2, `x` (execute) = 1.*

| Command | Description | Example |
| :--- | :--- | :--- |
| `chmod <mode> <file>` | Change a file's permissions (numeric mode). | `chmod 755 script.sh` (User can rwx, Group/Other can r-x) |
| `chmod u+x <file>` | Add execute permission for the user (symbolic mode). | `chmod +x script.sh` |
| `chown <user> <file>` | Change the owner of a file. | `chown www-data index.html` |
| `chown <user>:<group> <file>` | Change the owner and group of a file. | `chown admin:admins config.ini` |
| `chown -R <user>:<group> <dir>` | Recursively change ownership of a directory. | `chown -R nginx:nginx /var/www/html` |

---

### System Information & Monitoring

| Command | Description | Example |
| :--- | :--- | :--- |
| `df -h` | Display disk space usage in human-readable format. | `df -h` |
| `du -h <dir>` | Display directory space usage in human-readable format. | `du -sh /var/log` (show summary size of log dir) |
| `free -h` | Display memory and swap usage in human-readable format. | `free -h` |
| `top` | Interactive task manager. Shows running processes and system usage. | `top` (press 'q' to quit) |
| `htop` | An improved, more user-friendly version of `top` (may need to be installed). | `htop` |
| `ps aux` | List all running processes in detail. | `ps aux` |
| `uname -a` | Print all system information (kernel version, OS, etc.). | `uname -a` |
| `lscpu` | Display information about the CPU architecture. | `lscpu` |

---

### Process Management

| Command | Description | Example |
| :--- | :--- | :--- |
| `kill <PID>` | Send a signal to terminate a process by its Process ID (PID). | `kill 12345` |
| `kill -9 <PID>` | Forcefully kill a process (SIGKILL). Use as a last resort. | `kill -9 12345` |
| `pkill <process_name>` | Kill a process by its name. | `pkill firefox` |
| `<command> &` | Run a command in the background. | `sleep 300 &` |
| `jobs` | List background jobs. | `jobs` |
| `fg %<job_num>` | Bring a background job to the foreground. | `fg %1` |

---

### Networking

| Command | Description | Example |
| :--- | :--- | :--- |
| `ping <host>` | Check network connectivity to a host. | `ping google.com` |
| `ip addr show` | Display IP addresses and network interfaces (modern). | `ip a` (short form) |
| `ifconfig` | Display IP addresses and network interfaces (older). | `ifconfig` |
| `ssh <user>@<host>` | Securely connect to a remote host. | `ssh admin@192.168.1.100` |
| `scp <source> <dest>` | Securely copy files between hosts. | `scp file.txt user@remote:/home/user/` |
| `wget <url>` | Download a file from a URL. | `wget https://example.com/file.zip` |
| `curl <url>` | Transfer data from or to a server (can also display content). | `curl -O https://example.com/file.zip` |

---

### Archives & Compression

| Command | Description | Example |
| :--- | :--- | :--- |
| `tar -cvf <arch>.tar <files>` | Create a `.tar` archive. | `tar -cvf archive.tar file1.txt file2.txt` |
| `tar -xvf <arch>.tar` | Extract from a `.tar` archive. | `tar -xvf archive.tar` |
| `tar -czvf <arch>.tar.gz <files>` | Create a gzipped tar archive. | `tar -czvf project.tar.gz /home/user/project` |
| `tar -xzvf <arch>.tar.gz` | Extract a gzipped tar archive. | `tar -xzvf project.tar.gz` |
| `zip <arch>.zip <files>` | Create a `.zip` archive. | `zip images.zip img1.jpg img2.png` |
| `unzip <arch>.zip` | Extract a `.zip` archive. | `unzip images.zip` |

---

### Package Management

| Distro Family | Update Packages | Install a Package | Remove a Package |
| :--- | :--- | :--- | :--- |
| **Debian/Ubuntu** | `sudo apt update && sudo apt upgrade` | `sudo apt install <pkg>` | `sudo apt remove <pkg>` |
| **Red Hat/Fedora** | `sudo dnf upgrade` | `sudo dnf install <pkg>` | `sudo dnf remove <pkg>` |
| **Arch Linux** | `sudo pacman -Syu` | `sudo pacman -S <pkg>` | `sudo pacman -R <pkg>` |

---

### Shell Shortcuts & Power Tools

| Shortcut / Symbol | Description | Example |
| :--- | :--- | :--- |
| `Ctrl + C` | Interrupt (stop) the current command. | |
| `Ctrl + Z` | Suspend the current command (send to background). | |
| `Ctrl + D` | Log out of the current session (like `exit`). | |
| `sudo <command>` | Run a command with superuser (root) privileges. | `sudo apt update` |
| `!!` | Repeat the last command. | `sudo !!` (run previous command with sudo) |
| `|` (Pipe) | Sends the output of one command as input to another. | `ps aux | grep "nginx"` |
| `>` (Redirect) | Redirects command output to a file (overwrites). | `ls -l > file_list.txt` |
| `>>` (Append) | Appends command output to a file. | `echo "New log entry" >> app.log` |
| `history` | Shows a list of previously used commands. | `history` |
| `man <command>` | Show the manual page for a command. | `man ls` |
