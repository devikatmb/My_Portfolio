# My Portfolio
## Tools Installed
- Cursor IDE - A desktop coding application
- Git - Installed from git-scm.com. 
  Works behind the scenes on the laptop.
  Connected successfully to GitHub account.
- Git Bash - Came along with Git installation.
  This is what I actually used as terminal.

## Tools Used
- GitHub (browser) - To store files online
- Git Bash - To connect laptop to GitHub
- PowerShell - To finally push files to GitHub

## My Journey - Step by Step

Step 1: Read the instructions
- Received the task and understood what to do

Step 2: Installed Cursor IDE
- Went to cursor.com and downloaded it
- It took more than 10 minutes to install
- Finally figured out how to open it 
  as a desktop app

Step 3: Tried to find Extensions in Cursor
- Searched for Claude Code extension
- Searched for Codex extension
- Could not find either of them in marketplace

Step 4: Created GitHub account and repository
- Went to github.com and created an account
- Created a public repository called My_Portfolio

## 3 Ways I Tried to Push README to GitHub

Way 1 - Directly on GitHub (browser)
- Created README file directly on GitHub website
- Typed content and clicked Commit
- This WORKED but was not the technical way
- Limitation: Cannot use coding tools this way

Way 2 - Through Cursor Terminal
- Opened terminal in Cursor
- Typed git init command
- FAILED because Git was was installed but 
  not connected to GitHub at that point
- Reason for failure: The connection between 
  Git and GitHub was established only later after trying way 3

Way 3 - Through Git Bash and PowerShell
- Installed Git Bash from git-scm.com
- Opened Git Bash and ran these commands:
  - git init
  - git remote add origin
  - Created README.md file
  - git add README.md
  - git commit
  - git branch -M main
  - git push origin main
- FAILED in Git Bash because could not 
  paste Personal Access Token
- Switched to PowerShell
- Generated Personal Access Token from GitHub
- Used token as password
- This WORKED successfully!

## What I Learned
- How to install developer tools
- How to create a GitHub account and repository
- How to try multiple approaches when stuck
- How to use Git Bash and PowerShell
- How to generate and use Personal Access Token
- Connection between Git, GitHub, Cursor, Codex, Claude and how they are used for junior growth marketing specialist role
- Git works behind the scenes and needs to be connected to GitHub account to function
- Patience and problem solving are more important than getting it right the first time
