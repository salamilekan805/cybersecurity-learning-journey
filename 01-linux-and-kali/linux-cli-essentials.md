# Linux CLI Essentials — TS Academy

**Source:** TS Academy Linux CLI / Linux Fundamentals practical class highlights  
**Purpose:** Quick reference for navigating Kali Linux and working with files, commands, permissions and processes.

## 1. Directories and files
- `pwd` — show the current working directory.
- `ls` — list files and directories.
- `cd` — change directory.
- `mkdir` — create a directory.
- `rmdir` — remove an empty directory.
- `touch` — create an empty file.
- `cp` — copy files or directories.
- `mv` — move or rename files.
- `rm` — remove files. Check the target carefully before using it.

## 2. Search
- `find` — locate files and directories by name or other criteria.
- `grep` — search text for a word or pattern.

## 3. Network basics
- `ip addr` — display network interface and IP address information.
- `ping` — test whether a host responds over the network.

Only test systems and hosts you are authorised to access.

## 4. Output and reading files
- `cat file.txt` — display a file's contents.
- `less file.txt` — read long output one screen at a time; press `q` to quit.
- `>` — redirect output to a file, replacing its previous contents.
- `>>` — append output to the end of a file.
- `|` — pass the output of one command to another command.

Example: `ls -l | less`

## 5. Permissions and ownership
- `ls -l` — view file type and permissions.
- `chmod` — change permissions.
- `chown` — change file owner or group.
- `sudo` — run an approved command with administrator privileges.
- `su` — switch to another user account.

Permission groups are owner, group and others. The basic permissions are read (`r`), write (`w`) and execute (`x`).

## 6. Processes
- `ps` — display process information.
- `top` — view running processes and system activity.

## 7. Getting help
- `man command` — open the manual page for a command.
- `command --help` — show a command's help information.

## 8. Keyboard shortcuts and terminal navigation
- **Tab** — autocomplete commands, paths and filenames.
- **Up / Down arrows** — move through command history.
- **Ctrl + C** — interrupt the foreground command.
- **Ctrl + L** — clear the terminal display.

## 9. Combining commands
- `command1 && command2` — run the second command only if the first succeeds.
- `command1 ; command2` — run the second command after the first, regardless of success.

## Safe practice reminders
- Check your current location with `pwd` before file operations.
- Use `ls` to confirm filenames before moving or deleting anything.
- Be especially careful with `rm`, `sudo` and permission changes.
- Practise in your own Kali VM or another authorised lab environment.

---
**Learning note:** This is a concise personal reference based on the Linux CLI topics identified from the TS Academy class highlights and the learner's CLI checklist. It is a study aid, not a verbatim copy of the original handout.
