## Tools Installed

### Cursor IDE

* A desktop coding application

### Git

* Installed from git-scm.com
* Works behind the scenes on the laptop
* Connected successfully to GitHub account

### Git Bash

* Came along with Git installation
* Used as the primary terminal for Git commands

## Tools Used

### GitHub (Browser)

* Used to store files online
* Created and managed repositories
* Used to edit the README file directly in the browser

### Git Bash

* Used to connect the laptop to GitHub
* Ran Git commands for version control

### PowerShell

* Used to complete the initial push to GitHub

### Cursor IDE

* Used to update the README file after discovering available AI models
* Used to explore available AI coding models and development features
* Found that both Codex and Claude models are available through Cursor's Model Settings

---

# My Journey - Step by Step

## Step 1: Read the Instructions

* Received the task and understood what needed to be done

## Step 2: Installed Cursor IDE

* Visited cursor.com and downloaded Cursor
* Installation took more than 10 minutes
* Figured out how to launch it as a desktop application

## Step 3: Explored AI Models in Cursor

* Initially searched for Claude Code and Codex extensions in the marketplace
* Could not find them as installable extensions
* Later discovered that both Claude and Codex models are available directly through Cursor's Model Settings

## Step 4: Created GitHub Account and Repository

* Created a GitHub account
* Created a public repository named **My_Portfolio**

---

# How I Created and Updated the README

## Step 1 - Pushed an Empty README Using Git Commands

* Created an empty README.md file locally
* Used Git commands to initialize the repository and connect it to GitHub
* Successfully pushed the empty README file to the remote repository

## Step 2 - Edited the README in GitHub Browser

* Opened the repository on GitHub
* Edited the README file directly in the browser
* Committed the changes through the GitHub interface

## Step 3 - Updated the README Using Cursor

* Continued exploring Cursor features
* Found that Codex and Claude models were available through Cursor's Model Settings
* Updated the README file in Cursor to include this information
* Committed and pushed the updated README to the remote GitHub repository

---

# Git Commands Used

```bash
git init
git remote add origin
git add README.md
git commit
git branch -M main
git push origin main
```

### Challenge Encountered

* Git Bash could not properly handle pasting the GitHub Personal Access Token during authentication

### Solution

* Switched to PowerShell
* Generated a Personal Access Token on GitHub
* Used the token for authentication

### Result

* Successfully pushed the repository to GitHub

---

# What I Learned

* How to install developer tools
* How to create a GitHub account and repository
* How Git and GitHub work together
* How to use Git Bash and PowerShell
* How to generate and use a GitHub Personal Access Token
* How to edit files directly on GitHub and locally through Cursor
* How to troubleshoot issues by trying multiple approaches
* How Cursor IDE provides access to AI coding models such as Claude and Codex through Model Settings
* The relationship between Git, GitHub, Cursor, Claude, and Codex in a development workflow
* Git operates locally and must be connected to GitHub for remote collaboration and code storage
* Patience and problem-solving are often more important than getting everything right on the first attempt

# Reflection

This exercise helped me understand the practical workflow of setting up development tools, connecting Git to GitHub, working with repositories, and updating files through different methods. I learned how to push files using Git commands, edit content directly in GitHub, and use Cursor to make further improvements before pushing updates to the remote repository. I also learned that technical tasks often require experimentation, troubleshooting, and persistence before reaching a successful outcome.