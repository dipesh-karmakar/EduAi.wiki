# Welcome to the EduAi wiki!

## Setup (Git Wiki – Initial Setup & Daily Synchronization)

### 1. Install Git and GitHub CLI

Update the package repository and install Git and GitHub CLI.

```bash
sudo apt update && sudo apt install git gh -y
```

### 2. Configure Git Identity

Configure your Git username and email address.

```bash
git config --global user.name "Your Name" && git config --global user.email "your.email@example.com"
```

### 3. Authenticate with GitHub

Authenticate your local Git environment with GitHub.

```bash
gh auth login
```

Follow the interactive prompts to complete authentication.

### 4. Clone an Existing GitHub Repository

Download the existing repository to your local machine.

```bash
git clone https://github.com/dipesh-karmakar/EduAi
```

This creates a local copy of the `EduAi` repository.

### 5. Daily Sync Workflow

Execute the following commands whenever you want to synchronize your local changes with the GitHub repository.

#### Daily Synchronization – Quick Reference

```bash
git pull origin main
git add .
git commit -m "Describe the changes you made"
git push -u origin main
```

**Note:** Replace the example username, email and commit message with your actual details.


