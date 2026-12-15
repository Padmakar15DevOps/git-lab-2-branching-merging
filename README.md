# Git and GitHub Practical Labs

## Project Overview

This repository contains my hands-on Git and GitHub practical exercises. The purpose of this project is to learn version control, branching, merging, cloning, and Pull Request workflows.

## Labs Completed

### Lab 1 – Local Git Repository

**Objectives:**
- Create a local Git repository.
- Create `myscript.sh`.
- Stage files using `git add`.
- Commit changes using `git commit`.
- Check repository status and commit history.

**Commands practiced:**
```bash
git init
git status
git add myscript.sh
git commit -m "My first commit"
git log
```

### Lab 2 – Branching and Merging

**Objectives:**
- Create a new branch named `modify`.
- Modify the script.
- Commit changes in the feature branch.
- Merge changes into `main`.
- Create and merge Pull Request #1.

**Commands practiced:**
```bash
git branch
git branch modify
git switch modify
git add myscript.sh
git commit -m "Modified script"
git switch main
git merge modify
git push origin main
```

**GitHub:** Pull Request #1 – Merged.

### Lab 3 – Clone and Pull Request

**Objectives:**
- Clone the GitHub repository.
- Verify the local repository.
- Create a branch named `updatevar`.
- Create `Lab-3/script1.sh`.
- Stage and commit changes.
- Push the feature branch to GitHub.
- Create and merge Pull Request #2.

**Commands practiced:**
```bash
git clone <repository-url>
git switch main
git pull origin main
git switch -c updatevar
git add .
git commit -m "Add Lab 3 script1.sh"
git push -u origin updatevar
git switch main
git pull origin main
```

**GitHub:** Pull Request #2 – Merged.

## Tools Used

- Git
- GitHub
- Visual Studio Code
- Windows PowerShell

## Repository Structure

git-lab-2-branching-merging/
│
├── Lab-1/
│   └── myscript.sh
│
├── Lab-2/
│   └── myscript.sh
│
├── Lab-3/
│   └── script1.sh
│
├── myscript.sh
└── README.md

## Practical Results

- Completed three Git practical labs.
- Practiced local and remote repositories.
- Practiced feature branches and merging.
- Successfully created and merged two Pull Requests.

## Author

Padmakar

## GitHub Repository

[Git Lab Practice Repository](https://github.com/Padmakar15DevOps/git-lab-2-branching-merging)
