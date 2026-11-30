# Project Structure – FourWeekTraining

This document explains how the files in the `FourWeekTraining` GitHub repository can be organised. The structure is intended to make the four-week cybersecurity industrial training diary easy to read and navigate.

## 1. Recommended Repository Structure

Keep the Markdown diary files in the repository's main (root) folder and store practical screenshots in separate week-wise folders.

```text
FourWeekTraining/
│
├── README.md
├── TRAINING-OVERVIEW.md
├── Week-01-Kali-Linux-Fundamentals.md
├── Week-02-Networking-Metasploitable-TryHackMe.md
├── Week-03-RustScan-SSH-VSFTPD.md
├── Week-04-Nmap-Wireless-Wireshark-BurpSuite.md
├── SOFTWARE-AND-TOOLS.md
├── GLOSSARY.md
├── FINAL-REFLECTION.md
├── SCREENSHOTS-GUIDE.md
├── PROJECT-STRUCTURE.md
│
└── screenshots/
    ├── week-01/
    ├── week-02/
    ├── week-03/
    └── week-04/
```

The screenshot folders can be added when you have genuine images to upload. Empty folders may not appear in GitHub until they contain a file.

## 2. Purpose of Each File

| File | Purpose |
|---|---|
| `README.md` | Main introduction and starting point of the repository |
| `TRAINING-OVERVIEW.md` | Training details, objectives and overall learning plan |
| `Week-01-Kali-Linux-Fundamentals.md` | Kali Linux, terminal commands, permissions and logs |
| `Week-02-Networking-Metasploitable-TryHackMe.md` | Networking basics, Metasploitable 2 and TryHackMe |
| `Week-03-RustScan-SSH-VSFTPD.md` | RustScan, archive handling, SSH and VSFTPD |
| `Week-04-Nmap-Wireless-Wireshark-BurpSuite.md` | Nmap, wireless concepts, Wireshark and Burp Suite |
| `SOFTWARE-AND-TOOLS.md` | Short descriptions of the tools studied |
| `GLOSSARY.md` | Meanings of important cybersecurity and networking terms |
| `FINAL-REFLECTION.md` | Learning experience, skills developed and conclusion |
| `SCREENSHOTS-GUIDE.md` | Instructions for organising and embedding screenshots |
| `PROJECT-STRUCTURE.md` | Explanation of the repository layout |

## 3. Screenshot Folder Purpose

| Folder | Store relevant evidence from |
|---|---|
| `screenshots/week-01/` | Kali Linux commands, permissions and log activities |
| `screenshots/week-02/` | Networking notes, Metasploitable 2 and TryHackMe |
| `screenshots/week-03/` | RustScan setup, SSH practice and VSFTPD study |
| `screenshots/week-04/` | Nmap, Wireshark, Burp Suite and authorised wireless lab work |

Use clear filenames, for example:

```text
screenshots/week-01/kali-terminal.png
screenshots/week-02/tryhackme-lab.png
screenshots/week-03/rustscan-setup.png
screenshots/week-04/wireshark-packet-capture.png
```

Only include images that you actually captured. Do not add fabricated results or screenshots.

## 4. Upload Order on GitHub

If you are uploading the files one by one from an Android phone, this order is convenient:

1. `README.md`
2. `TRAINING-OVERVIEW.md`
3. Week 1 diary file
4. Week 2 diary file
5. Week 3 diary file
6. Week 4 diary file
7. `SOFTWARE-AND-TOOLS.md`
8. `GLOSSARY.md`
9. `FINAL-REFLECTION.md`
10. `SCREENSHOTS-GUIDE.md`
11. `PROJECT-STRUCTURE.md`
12. Your genuine screenshots, organised by week

For each file, open the repository, select **Add file → Upload files**, choose the file, enter a meaningful commit message and select **Commit changes**. The exact labels may vary slightly in the GitHub mobile interface.

## 5. Linking Between Markdown Files

You can add links between files so that readers can move through the diary easily.

Examples for files stored in the repository root:

```markdown
[Training Overview](TRAINING-OVERVIEW.md)

[Week 1](Week-01-Kali-Linux-Fundamentals.md)

[Week 2](Week-02-Networking-Metasploitable-TryHackMe.md)

[Week 3](Week-03-RustScan-SSH-VSFTPD.md)

[Week 4](Week-04-Nmap-Wireless-Wireshark-BurpSuite.md)
```

These are examples of Markdown links. Add them to `README.md` if you want a navigation section on the repository home page.

## 6. Final Repository Checklist

- [ ] All diary Markdown files have been uploaded.
- [ ] File names match the links in `README.md`.
- [ ] The weekly diary files are in the intended locations.
- [ ] Screenshot folders contain only genuine, relevant images.
- [ ] Screenshot links open correctly.
- [ ] No passwords, private keys, VPN configuration files or confidential information have been uploaded.
- [ ] The repository description clearly identifies it as a cybersecurity industrial training diary.

---

**Note:** This repository documents learning activities and practice. It should not imply that a scan, vulnerability finding, penetration test or security assessment was completed unless you have genuine evidence of that work and permission to perform it.
