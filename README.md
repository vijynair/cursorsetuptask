# cursorsetuptask
Cursor ID setup with Codex and Claude Code

This repository documents the setup process I completed for configuring **Cursor IDE** with the **Claude Code** and **Codex** extensions, as part of an onboarding task.

---

##  Tools Installed

| Tool | Description |
|------|-------------|
| [Cursor IDE](https://cursor.com/) | AI-powered code editor built on VS Code |
| Claude Code (Extension) | Anthropic's AI coding assistant inside Cursor |
| Codex (Extension) | OpenAI's AI coding assistant inside Cursor |
| Git | Version control to manage and push code |
| GitHub | Remote repository hosting for this project |

---

## Steps Completed

### 1. Installed Cursor IDE
- Downloaded the installer from [cursor.com](https://cursor.com/)
- Ran the installer and launched the application successfully

### 2. Added Claude Code Extension
- Opened Extensions panel (`Ctrl+Shift+X`)
- Searched for "Claude Code"
- Installed and logged in with my Claude/Anthropic account

### 3. Added Codex Extension
- Searched for "Codex" in Extensions
- Installed and logged in with my OpenAI account

### 4. Created a GitHub Account & Repository
- Signed up at [github.com](https://github.com/)
- Created a new **public** repository named `cursorsetuptask`
- Initialized it with a README file

### 5. Cloned the Repository in Cursor
- Copied the HTTPS clone URL from GitHub
- Used `git clone` in the terminal to download it locally
- Opened the folder in Cursor via **File → Open Folder**

### 6. Created This README.md
- Replaced the default README content with this detailed documentation
- Saved the file using `Ctrl+S`

### 7. Committed and Pushed to GitHub
- Used the terminal inside Cursor:
  ```bash
  git add README.md
  git commit -m "Add setup README with tools and steps"
  git push origin main
  ```


---

## Useful Links

- [Cursor IDE](https://cursor.com/)
- [GitHub](https://github.com/)
- [Git Download](https://git-scm.com/)
- [GitHub Personal Access Token Guide](https://docs.github.com/en/authentication/keeping-your-account-and-data-safe/creating-a-personal-access-token)
