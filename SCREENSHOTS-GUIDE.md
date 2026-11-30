# Screenshots Guide – Cybersecurity Industrial Training

This guide helps organise screenshots for the four-week cybersecurity training diary. Add only screenshots that you personally captured during your training or in an authorised practice lab.

**Student Name:** Harkamalpreet Kaur  
**Training Organisation:** Sensation Software Solutions, Mohali  
**Training Domain:** Cybersecurity  
**Repository:** `FourWeekTraining`

---

## 1. Before Adding Screenshots

- Use genuine screenshots from your own practice.
- Do not create screenshots to represent activities that you did not perform.
- Make sure terminal output and tool results are readable.
- Crop unnecessary desktop areas, but do not alter commands or results.
- Add a short caption explaining what each screenshot demonstrates.
- Remove or hide passwords, private keys, VPN configuration details, access tokens, personal information and other sensitive data.
- Do not publish confidential company information or information belonging to another person.
- Capture and share screenshots only from systems and networks you are authorised to use.

## 2. Suggested Screenshot Organisation

You can create a folder named `screenshots` in the repository and organise your images like this:

```text
FourWeekTraining/
│
├── screenshots/
│   ├── week-01/
│   │   ├── kali-terminal.png
│   │   ├── linux-file-commands.png
│   │   ├── file-permissions.png
│   │   └── system-logs.png
│   │
│   ├── week-02/
│   │   ├── network-addressing-notes.png
│   │   ├── osi-model-notes.png
│   │   ├── metasploitable-lab.png
│   │   └── tryhackme-lab.png
│   │
│   ├── week-03/
│   │   ├── rustscan-setup.png
│   │   ├── archive-handling.png
│   │   ├── ssh-session.png
│   │   └── vsftpd-study.png
│   │
│   └── week-04/
│       ├── nmap-practice.png
│       ├── wireshark-packet-capture.png
│       ├── burp-suite-interface.png
│       └── wireless-lab.png
│
└── SCREENSHOTS-GUIDE.md
```

These are suggested filenames and categories, not a claim that every activity has a screenshot. Keep only the images you actually have.

## 3. Suggested Captions

Use captions that accurately describe the image. Examples:

| Screenshot | Suggested caption |
|---|---|
| Kali Linux terminal | Kali Linux terminal used for practising basic commands |
| Linux file commands | Practice with file and directory management commands |
| File permissions | Demonstration of Linux file permissions |
| System logs | Viewing system log information |
| Metasploitable 2 | Metasploitable 2 lab environment |
| TryHackMe | Cybersecurity learning platform used during training |
| RustScan | RustScan setup or practice in Kali Linux |
| SSH session | SSH remote-login practice in a lab |
| Nmap | Nmap interface or authorised lab scan |
| Wireshark | Captured packets displayed in Wireshark |
| Burp Suite | Burp Suite interface used to explore web traffic |

Change each caption if it does not accurately match your screenshot.

## 4. Add Screenshots to a Weekly Markdown File

To display an image inside a weekly diary file, use a relative path.

For example, if the image is saved as `screenshots/week-01/kali-terminal.png`, add:

```markdown
## Practical Screenshot

![Kali Linux terminal](../screenshots/week-01/kali-terminal.png)

**Figure 1:** Kali Linux terminal used for practising basic commands.
```

The relative path above assumes the weekly Markdown file is inside a folder one level below the repository root. If your weekly files are stored directly in the repository root, use:

```markdown
![Kali Linux terminal](screenshots/week-01/kali-terminal.png)
```

Choose the path that matches your actual folder structure.

## 5. Upload Screenshots to GitHub Using Android

1. Open your `FourWeekTraining` repository on GitHub.
2. Open the folder where you want to store the screenshot.
3. If the folder does not exist, create it by adding a file whose path begins with the folder name, such as `screenshots/week-01/README.md`.
4. Select **Add file** and then **Upload files**.
5. Choose the screenshot images from your phone.
6. Wait for the upload to finish.
7. Add a clear commit message, such as `Add Week 1 training screenshots`.
8. Select **Commit changes**.

You can upload a few images at a time rather than uploading every screenshot together.

## 6. Screenshot Checklist

Before committing, check:

- [ ] The screenshot is genuine and relevant to the training diary.
- [ ] The image is readable.
- [ ] No password, token, private key or VPN configuration is visible.
- [ ] No confidential or personal information is exposed.
- [ ] The filename describes the image.
- [ ] The weekly diary contains a matching caption.
- [ ] The image path in the Markdown file is correct.

---

## 7. Important Note

A screenshot is supporting evidence, not a replacement for an explanation. In the weekly diary, briefly describe what you were learning, what the tool or command is used for, and what the screenshot actually shows. Do not claim a scan succeeded, a vulnerability was found, or a password was tested or recovered unless your genuine authorised lab evidence supports that statement.
