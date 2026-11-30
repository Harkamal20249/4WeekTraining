# Week 1 – Kali Linux and Linux Fundamentals

**Training Organisation:** Sensation Software Solutions, Mohali  
**Student:** Harkamalpreet Kaur  
**Branch:** Computer Science and Engineering (CSE)  
**Branch Roll Number:** 2415097  
**University Roll Number:** 243497  
**Training Domain:** Cybersecurity

---

## Weekly Introduction

During the first week of my cybersecurity industrial training, I was introduced to Kali Linux and the Linux command-line environment. The main focus was to understand basic terminal commands, file and directory handling, package management, users and groups, file permissions, and system logs.

These topics helped me build a foundation for using Linux-based cybersecurity tools in the following weeks.

## 1. Introduction to Kali Linux

Kali Linux is a Linux distribution used in cybersecurity learning and security testing. During this week, I became familiar with using its terminal and entering commands to interact with the operating system.

## 2. Basic Linux Commands

I practised commands to identify the current user, check the working directory, list files and move between directories.

```bash
whoami
pwd
ls
cd /
cd ..
mkdir class
cd class
```

**What I learned:**

- `whoami` displays the current logged-in username.
- `pwd` displays the present working directory.
- `ls` lists files and directories.
- `cd` changes the current directory.
- `cd ..` moves to the parent directory.
- `mkdir` creates a new directory.

## 3. File and Directory Management

I learned how to create, view and edit files, and how to remove files and directories.

```bash
touch file.txt
nano file.txt
cat file.txt
rm file.txt
rmdir class
```

I also practised creating files with different extensions, such as `.txt`, `.py`, `.zip` and `.mp4`, to understand file creation and naming.

### Output Redirection

I learned how to save command output or text into a file using redirection operators.

```bash
echo "hello" > file.txt
cat file.txt
echo "hello again" >> file.txt
cat file.txt
```

- `>` writes content to a file and overwrites existing content.
- `>>` appends content to the end of a file.
- `cat` displays the contents of a file.

### Removing Files and Directories

I learned that `rm` is used to remove files, while `rmdir` removes an empty directory. A directory containing files cannot be removed with `rmdir` until its contents are removed.

## 4. Getting Help in Linux

I practised using built-in help and manual commands to understand command usage.

```bash
ls --help
man ls
whatis rm
```

- `--help` displays a short help guide for a command.
- `man` opens the manual page.
- `whatis` gives a brief description of a command.

## 5. APT Package Management

I was introduced to APT, the package-management system used by Kali Linux. I learned that package management is used to update package information, install software and maintain installed packages.

Commands covered included:

```bash
sudo apt update
sudo apt upgrade
sudo apt full-upgrade
sudo apt install <package-name>
sudo apt remove <package-name>
sudo apt autoremove
apt search <package-name>
```

**What I learned:**

- `apt update` refreshes the package information available from configured repositories.
- `apt upgrade` upgrades installed packages where possible.
- `apt full-upgrade` can handle package changes that may be required during a full upgrade.
- `apt install` installs a package.
- `apt remove` removes an installed package.
- `apt autoremove` removes packages that are no longer required.
- `apt search` searches for packages.

Package installation and system upgrades should be performed carefully, after checking the package name and the changes proposed by the system.

## 6. Linux Users and Groups

I studied the concept of users and groups in Linux. Users represent accounts on the system, while groups help organise permissions for multiple users.

Commands covered in the notes included:

```bash
whoami
id
groups
```

These commands help display the current user identity, user and group IDs, and group memberships.

## 7. File Permissions and Ownership

I learned that Linux uses permissions to control who can read, write or execute a file.

The three basic permissions are:

| Permission | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |

Permissions are considered for three categories:

- Owner – the user who owns the file.
- Group – users belonging to the file's group.
- Others – all other users.

Commands covered included:

```bash
ls -l
stat file.txt
chmod 600 file.txt
chmod 644 file.txt
chmod u+x file.txt
chown <user>:<group> file.txt
umask
```

**What I learned:**

- `ls -l` displays file details, including permissions and ownership.
- `stat` displays detailed file information.
- `chmod` changes file permissions.
- `chown` changes file ownership.
- `umask` controls the default permissions removed when new files and directories are created.

I also learned that numeric permissions such as `600` and `644` represent different combinations of read, write and execute permissions for the owner, group and others.

## 8. System Logs

I was introduced to Linux log files and learned that logs help administrators understand system activity and investigate problems.

Commands covered included:

```bash
cd /var/log
ls
cat auth.log
tail auth.log
tail -f auth.log
sudo journalctl
sudo journalctl -f
```

- `/var/log` is a common location for system log files.
- `cat` displays file contents.
- `tail` displays the end of a file.
- `tail -f` follows a file as new lines are added.
- `journalctl` is used to view logs collected by the systemd journal.

The availability and names of log files can differ depending on the Linux distribution and its configuration.

## 9. Introduction to SSH

I was introduced to SSH (Secure Shell), which is used to access and administer another system over a network through an encrypted connection.

The basic SSH command format is:

```bash
ssh <username>@<host>
```

I learned the purpose of SSH and how it is used for remote login. The exact remote host and login details should be kept private.

## Learning Outcomes

By the end of Week 1, I had:

- Become familiar with the Kali Linux terminal.
- Practised basic commands for navigation and file management.
- Learned how to create, view, edit and remove files.
- Understood output redirection using `>` and `>>`.
- Learned how to use command help and manual pages.
- Studied APT package management.
- Understood the basic concepts of Linux users and groups.
- Learned about file permissions, ownership and `umask`.
- Been introduced to system logs and SSH.

## Challenges and Practice

The main learning activity during this week was becoming comfortable with Linux commands and understanding what each command does. I practised commands in the terminal and observed how file operations, permissions and package-management commands affect the system.

Add any specific errors or troubleshooting experiences here if you recorded them during training.

## Screenshots to Add

Add your own screenshots in the repository's `Screenshots/Week-01/` folder.

Suggested screenshots:

1. Kali Linux terminal showing basic commands.
2. Creating and navigating directories.
3. Creating and viewing a text file.
4. Using `>` and `>>` for output redirection.
5. APT package-management commands.
6. Linux user and group information.
7. File permissions using `ls -l` and `chmod`.
8. Viewing system logs.

## Weekly Summary

The first week provided the foundation for my cybersecurity training. I learned how to work with the Kali Linux terminal, manage files and directories, use APT, understand Linux users and groups, and control file access through permissions. I was also introduced to system logs and SSH. These skills are useful for working with Linux systems and cybersecurity tools in later practical exercises.

---

*This diary entry is based on the Week 1 topics and handwritten notes shared for this training. Screenshots and actual command outputs will be added separately as evidence. Commands should be run only on systems where I have permission.*
