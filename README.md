# 🥷 Claude Code — Beginner's Getting Started Guide

> A step-by-step walkthrough for setting up and using **Claude Code**, Anthropic's AI-powered coding assistant, from absolute zero. No prior experience needed.

---

## 📋 Table of Contents

- [What is Claude Code?](#what-is-claude-code)
- [Prerequisites](#prerequisites)
- [Part 1 — Install Claude Code](#part-1--install-claude-code)
- [Part 2 — Set Up the Project](#part-2--set-up-the-project)
- [Part 3 — Launch Claude Code](#part-3--launch-claude-code)
- [Part 4 — First Commands](#part-4--first-commands)
- [Resources](#resources)

---

## What is Claude Code?

**Claude Code** is a command-line tool built by Anthropic that brings Claude AI directly into your terminal. Instead of copy-pasting code to a chat window, you run Claude *inside* your project folder — it can read your files, understand your codebase, make edits, and help you build features, all through natural language.

Think of it as having an AI pair programmer living in your terminal.

---

## Prerequisites

Before starting, make sure you have the following installed:

| Tool | Why you need it | Install |
|------|----------------|---------|
| **Node.js** (v18+) | Required to run Claude Code | [nodejs.org](https://nodejs.org) |
| **Git** | To clone the starter project | [git-scm.com](https://git-scm.com) |
| **VS Code** | Code editor for viewing files | [code.visualstudio.com](https://code.visualstudio.com) |
| **Anthropic Account** | To authenticate Claude Code | [console.anthropic.com](https://console.anthropic.com) |

To check if Node.js is installed, open your terminal and run:
```bash
node -v
```
You should see a version number like `v20.x.x`. If not, install it from the link above.

---

## Part 1 — Install Claude Code

Open your terminal and run the following command to install Claude Code globally on your machine:

```bash
npm install -g @anthropic-ai/claude-code
```

> **What this does:** Downloads the Claude Code CLI tool so you can use the `claude` command anywhere on your computer.

✅ To verify the install worked:
```bash
claude --version
```

---

## Part 2 — Set Up the Project

We'll use a sample project called **Claude Shinobi** — a pre-built web app that gives us real code to practice with.

### Step 1 — Create your working folder

```bash
mkdir claude-net-ninja
cd claude-net-ninja
```

### Step 2 — Clone the starter project

```bash
git clone https://github.com/iamshaunjp/claude-shinobi-final.git
```

### Step 3 — Rename the cloned folder

After cloning, rename the folder from `claude-shinobi-final` to `shinobi`:

**Mac/Linux:**
```bash
mv claude-shinobi-final shinobi
```

**Windows (Command Prompt):**
```cmd
rename claude-shinobi-final shinobi
```

### Step 4 — Clean up AI config files

Navigate into the `shinobi` folder and delete these two files (they'll be rebuilt as you learn):
- `.mcp.json`
- `CLAUDE.md`

You can delete them in VS Code or via the terminal:
```bash
cd shinobi
rm .mcp.json CLAUDE.md
```

> **Windows users:** Use `del .mcp.json CLAUDE.md` instead.

### Step 5 — Open in VS Code

```bash
code .
```

> This opens the `shinobi` folder in VS Code. If `code .` doesn't work, open VS Code manually and use **File → Open Folder**.

### Step 6 — Install dependencies and run the app

Inside the `shinobi` folder, install the project's packages and start the dev server:

```bash
npm install
npm run dev
```

You should see the app running in your browser (usually at `http://localhost:5173` or similar). Keep this terminal open.

---

## Part 3 — Launch Claude Code

Open a **new terminal window**, make sure you're still inside the `shinobi` folder, then type:

```bash
claude
```

The first time you run this, Claude Code will ask you to authenticate with your Anthropic account. Follow the prompts to log in.

### Terminal Setup (one-time)

Once inside Claude Code, run this setup command to configure your terminal integration:

```
/terminal-setup
```

> **Tip:** Press `Shift + Enter` to add a new line inside Claude Code without submitting — useful for writing longer, multi-line prompts.

---

## Part 4 — First Commands

Now the fun begins! Here are your first prompts to try with Claude Code:

### Ask Claude to describe the project
```
Can you provide me with a summary of what this project is?
```
Claude will read your files and explain the codebase to you in plain English.

### Create a new Git branch for your edits
```
Can you switch to a new branch called claude-edits
```
This keeps your AI-assisted changes separate from the original code — good practice!

---

## ✅ Checkpoint

After completing the steps above, you should have:

- [x] Claude Code installed globally
- [x] The `shinobi` project cloned and running locally
- [x] Claude Code launched inside your project
- [x] A `claude-edits` branch created for your work

---

## Resources

| Resource | Link |
|----------|------|
| Net Ninja Claude Code Tutorials (YouTube) | [Watch the series](https://www.youtube.com/playlist?list=PLqyUgadpThTlkF2lgMlu3PlUrl2dODiRk) |
| Claude Code Official Docs | [docs.anthropic.com](https://docs.anthropic.com) |
| Starter Project Repo | [iamshaunjp/claude-shinobi-final](https://github.com/iamshaunjp/claude-shinobi-final) |
| Anthropic Console | [console.anthropic.com](https://console.anthropic.com) |

---

## 📌 Notes

- This guide follows along with **Net Ninja's Claude Code Tutorial series** on YouTube.
- The guide will be updated as more tutorials are completed.
- If you get stuck, the Net Ninja YouTube comments section is a great resource.

---

*Last updated: April 2026 — Tutorial #1 complete*