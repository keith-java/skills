# Git Code Retrieval Guide

Complete guide for retrieving and analyzing code from GitLab repositories during exception analysis.

## Initial Setup

### Clone Repository

```bash
# HTTPS
git clone https://gitlab.com/group/project.git

# SSH (recommended for frequent access)
git clone git@gitlab.com:group/project.git

# Clone specific branch
git clone -b branch-name https://gitlab.com/group/project.git

# Clone with depth (faster, less history)
git clone --depth 10 https://gitlab.com/group/project.git
```

### Update Existing Repository

```bash
# Pull latest changes
git pull origin main

# Fetch without merging
git fetch origin

# Reset to remote state (discard local changes)
git fetch origin
git reset --hard origin/main
```

## Viewing Code

### View File Content

```bash
# View entire file
cat src/main/java/com/example/service/UserService.java

# View specific lines (lines 115-135)
sed -n '115,135p' src/main/java/com/example/service/UserService.java

# View with line numbers
cat -n src/main/java/com/example/service/UserService.java | sed -n '115,135p'

# View around specific line (context)
sed -n '120,130p' src/main/java/com/example/service/UserService.java
```

### View File at Specific Commit

```bash
# View file at specific commit
git show abc123:src/main/java/com/example/service/UserService.java

# View specific lines at commit
git show abc123:src/main/java/com/example/service/UserService.java | sed -n '115,135p'
```

### View Multiple Related Files

```bash
# View all Java files in directory
cat src/main/java/com/example/service/*.java

# View specific files
cat src/main/java/com/example/service/UserService.java \
    src/main/java/com/example/repository/UserRepository.java
```

## Searching Code

### Search in Files

```bash
# Search for string in all files
grep -r "getUserById" src/

# Search with line numbers
grep -rn "getUserById" src/

# Search in specific file type
grep -rn "getUserById" --include="*.java" src/

# Search for exact word
grep -rn -w "getUserById" src/

# Case insensitive search
grep -rni "getuserbyid" src/

# Search with context (3 lines before and after)
grep -rn -C 3 "getUserById" src/
```

### Search Using Git Grep

```bash
# Git grep (faster, searches tracked files)
git grep "getUserById"

# With line numbers
git grep -n "getUserById"

# In specific directory
git grep "getUserById" -- src/main/java/

# Search in specific file type
git grep "getUserById" -- '*.java'

# Search at specific commit
git grep "getUserById" abc123
```

### Find Files

```bash
# Find by name
find . -name "UserService.java"

# Find by pattern
find . -name "*Service.java"

# Find and view
find . -name "UserService.java" -exec cat {} \;
```

## Viewing History

### File History

```bash
# View commit history for file
git log --oneline -- src/main/java/com/example/service/UserService.java

# View detailed history
git log -p -- src/main/java/com/example/service/UserService.java

# View last 10 commits
git log --oneline -10 -- src/main/java/com/example/service/UserService.java

# View history with stats
git log --stat -- src/main/java/com/example/service/UserService.java

# View history for specific lines
git log -L 115,135:src/main/java/com/example/service/UserService.java
```

### Commit Details

```bash
# View specific commit
git show abc123

# View specific commit for file
git show abc123 -- src/main/java/com/example/service/UserService.java

# View commit message and stats
git show --stat abc123

# View commit with full diff
git show -p abc123
```

### View Changes

```bash
# View uncommitted changes
git diff

# View changes in specific file
git diff -- src/main/java/com/example/service/UserService.java

# Compare two commits
git diff abc123 def456

# Compare commits for specific file
git diff abc123 def456 -- src/main/java/com/example/service/UserService.java

# View changes in last 5 commits
git diff HEAD~5 HEAD

# View changes between branches
git diff main feature-branch
```

### Blame (Line History)

```bash
# View blame for file
git blame src/main/java/com/example/service/UserService.java

# View blame for specific lines
git blame -L 115,135 src/main/java/com/example/service/UserService.java

# View blame with email
git blame -e src/main/java/com/example/service/UserService.java
```

## Branch and Tag Operations

### List Branches

```bash
# List local branches
git branch

# List remote branches
git branch -r

# List all branches
git branch -a

# List branches containing commit
git branch --contains abc123
```

### Switch Branches

```bash
# Switch to branch
git checkout branch-name

# Create and switch to new branch
git checkout -b new-branch

# Switch to specific commit (detached HEAD)
git checkout abc123
```

### Tags

```bash
# List tags
git tag

# View tag details
git show v1.0.0

# Checkout tag
git checkout v1.0.0
```

## Advanced Operations

### Search in History

```bash
# Search commit messages
git log --grep="NullPointerException"

# Search for commits that added/removed string
git log -S "getUserById" --oneline

# Search for commits that changed string
git log -G "getUserById" --oneline

# Search in specific file history
git log -S "getUserById" -- src/main/java/com/example/service/UserService.java
```

### Bisect (Find Bug-Introducing Commit)

```bash
# Start bisect
git bisect start

# Mark current commit as bad
git bisect bad

# Mark known good commit
git bisect good v1.0.0

# Git will checkout commits, test and mark:
git bisect good  # if working
git bisect bad   # if broken

# Reset when done
git bisect reset
```

### Stash Changes

```bash
# Stash current changes
git stash

# List stashes
git stash list

# Apply stash
git stash apply

# Apply and remove stash
git stash pop
```

## Practical Workflows

### Workflow 1: Analyze Recent Bug

```bash
# Update repository
git pull origin main

# View recent commits
git log --oneline -10

# View changes in last commit
git show HEAD

# View changes in specific file
git diff HEAD~1 HEAD -- path/to/file.java

# View blame for problematic lines
git blame -L 100,120 path/to/file.java
```

### Workflow 2: Find When Bug Was Introduced

```bash
# View file history
git log --oneline -20 -- path/to/file.java

# Check each commit
git show abc123 -- path/to/file.java

# Or use bisect
git bisect start
git bisect bad HEAD
git bisect good v1.0.0
# ... test each commit
```

### Workflow 3: Compare Versions

```bash
# Compare current with tag
git diff v1.0.0 HEAD -- path/to/file.java

# Compare two tags
git diff v1.0.0 v1.1.0 -- path/to/file.java

# View file at different versions
git show v1.0.0:path/to/file.java
git show v1.1.0:path/to/file.java
```

### Workflow 4: Analyze Method History

```bash
# Find when method was added
git log -S "methodName" --oneline

# View method changes over time
git log -p -S "methodName" -- path/to/file.java

# View line history
git log -L 100,120:path/to/file.java
```

## GitLab Integration

### Clone from GitLab

```bash
# Get repository URL from GitLab project page
# HTTPS: https://gitlab.com/group/project.git
# SSH: git@gitlab.com:group/project.git

# With personal access token
git clone https://oauth2:TOKEN@gitlab.com/group/project.git
```

### View Merge Requests

```bash
# List merge requests (requires gitlab CLI or API)
# Use GitLab web interface for MR history

# View commits from merge request
git log origin/main..origin/feature-branch

# View changes from merge request
git diff origin/main...origin/feature-branch
```

### View CI/CD Pipelines

```bash
# Pipeline information is in GitLab UI
# Can view pipeline commits
git log --oneline --grep="CI" -10
```

## Tips for Exception Analysis

### 1. Always Update First

```bash
git pull origin main
```

### 2. Use Specific Line Ranges

```bash
# Focus on the exact lines from stack trace
sed -n '115,135p' path/to/file.java
```

### 3. Check Recent Changes

```bash
# See what changed recently
git log --oneline -5 -- path/to/file.java
git diff HEAD~3 HEAD -- path/to/file.java
```

### 4. Use Blame for Context

```bash
# Who wrote this code and when
git blame -L 115,135 path/to/file.java
```

### 5. Search for Related Code

```bash
# Find all usages of a method
git grep "methodName"

# Find all implementations
git grep "implements.*Interface"
```

### 6. Compare Working vs Broken

```bash
# If you know last working version
git diff v1.0.0 HEAD -- path/to/file.java
```

## Common Issues

### Issue: Repository Too Large

```bash
# Use shallow clone
git clone --depth 1 https://gitlab.com/group/project.git

# Or sparse checkout
git clone --filter=blob:none --sparse https://gitlab.com/group/project.git
cd project
git sparse-checkout set src/main/java/com/example/
```

### Issue: Detached HEAD

```bash
# If you checked out a commit and want to go back
git checkout main

# Or create branch from detached HEAD
git checkout -b new-branch
```

### Issue: Merge Conflicts

```bash
# Abort merge
git merge --abort

# Or resolve conflicts and commit
git add resolved-file.java
git commit
```

## Quick Reference

| Task | Command |
|------|---------|
| Clone | `git clone <url>` |
| Update | `git pull` |
| View file | `cat <file>` |
| View lines | `sed -n 'start,endp' <file>` |
| Search | `grep -rn "text" <dir>` |
| Git search | `git grep "text"` |
| History | `git log -- <file>` |
| Show commit | `git show <commit>` |
| Diff | `git diff <commit1> <commit2>` |
| Blame | `git blame <file>` |
| Find file | `find . -name "<pattern>"` |
