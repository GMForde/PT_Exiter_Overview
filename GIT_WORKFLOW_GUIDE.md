# Git Workflow Guide for PT_Exeter Projects

**Version:** 1.0
**Last Updated:** 2025-11-16
**Audience:** All developers (Junior, Senior, Automation Engineers)

---

## Table of Contents

1. [What is Git and Why Do We Use It?](#what-is-git-and-why-do-we-use-it)
2. [Our Three-Project Environment](#our-three-project-environment)
3. [Git Architecture Overview](#git-architecture-overview)
4. [Core Git Commands Explained](#core-git-commands-explained)
5. [Workflows by Role](#workflows-by-role)
   - [Junior Developers (OVERVIEW)](#junior-developers-overview)
   - [Senior Developers (DEV/STAGE)](#senior-developers-devstage)
   - [Automation Engineers (Claude Code)](#automation-engineers-claude-code)
6. [Common Scenarios](#common-scenarios)
7. [Troubleshooting](#troubleshooting)
8. [Quick Reference](#quick-reference)

---

## What is Git and Why Do We Use It?

### What is Git?

Git is a **version control system** that tracks changes to files over time. Think of it as:
- **Time machine** for your code (go back to any previous version)
- **Backup system** (GitHub stores complete history)
- **Collaboration tool** (coordinate changes between team members)
- **Audit trail** (see WHO changed WHAT and WHEN)

### Why Do We Use Git for Ignition Projects?

```
WITHOUT GIT:
- Manual file copying between environments
- "Which version was working?"
- Lost work if files corrupted
- No history of who changed what
- Difficult team collaboration

WITH GIT:
- Automated synchronization
- Complete version history
- Instant rollback capability
- Full audit trail for compliance
- Seamless team coordination
```

### Industrial/SCADA Specific Benefits

1. **Regulatory Compliance:** Full audit trail of all PLC/SCADA changes
2. **Root Cause Analysis:** "What changed before the failure?"
3. **Change Management:** Documented, trackable changes
4. **Disaster Recovery:** Clone from GitHub if server fails
5. **Safe Experimentation:** Try changes without breaking production

---

## Our Three-Project Environment

We have a **three-tier development pipeline**:

```
┌──────────────────────────────────────────────────────────────┐
│ OVERVIEW (Sandbox)                                           │
│ Purpose: Jr developer learning, exhibits, experimentation    │
│ Risk:    Zero - mistakes don't affect production            │
│ Git:     PT_Exiter_Overview.git                             │
└──────────────────────────────────────────────────────────────┘
                    ↓
           Harvest good work
                    ↓
┌──────────────────────────────────────────────────────────────┐
│ DEV (Development)                                            │
│ Purpose: Main development, integration testing, validation   │
│ Risk:    Low - controlled testing environment               │
│ Git:     PT_Exeter_Test_12NOV.git                           │
└──────────────────────────────────────────────────────────────┘
                    ↓
         Promote validated features
                    ↓
┌──────────────────────────────────────────────────────────────┐
│ STAGE (Production)                                           │
│ Purpose: Live production system                              │
│ Risk:    Production - only thoroughly tested code           │
│ Git:     PT_Exeter.git                                      │
└──────────────────────────────────────────────────────────────┘
```

### Project Locations

| Project | Remote Server (Windows) | Local WSL (Ubuntu) | GitHub Repository |
|---------|------------------------|-------------------|-------------------|
| **OVERVIEW** | `C:\Program Files\...\PT_Exiter_Overview` | `~/PT_Exiter_Overview` | `github.com/GMForde/PT_Exiter_Overview.git` |
| **DEV** | `C:\Program Files\...\PT_Exeter_Test_12NOV` | `~/PT_Exeter_Test_12NOV` | `github.com/GMForde/PT_Exeter_Test_12NOV.git` |
| **STAGE** | `C:\Program Files\...\PT_Exeter` | `~/PT_Exeter` | `github.com/GMForde/PT_Exeter.git` |

**CRITICAL:** Each project has its own Git repository. **Never push to the wrong repository!**

---

## Git Architecture Overview

### The Three Physical Locations

```
         ┌──────────────────────────────────────┐
         │         GITHUB (Central Hub)         │
         │     Cloud Backup & Sync Point        │
         │                                      │
         │    ┌──────────────────────────┐     │
         │    │  PT_Exeter.git           │     │
         │    │  (Master Repository)     │     │
         │    └──────────────────────────┘     │
         └──────────────────────────────────────┘
                  ↗                     ↖
           git push                git pull
           git pull                git push
                ↙                       ↘

┌─────────────────────┐         ┌─────────────────────┐
│  REMOTE SERVER      │         │  LOCAL WSL          │
│  (Production)       │    X    │  (Development)      │
│                     │   NO    │                     │
│  Windows            │  DIRECT │  Ubuntu             │
│  Ignition Designer  │ CONNECTION │  Claude Code     │
└─────────────────────┘ ←─────→ └─────────────────────┘

All communication goes THROUGH GitHub
Server and WSL never talk directly
```

### Key Insights

1. **GitHub is the bridge** - Server and WSL sync via GitHub, not directly
2. **Each location has full copy** - Complete Git history at all three locations
3. **No direct connection** - Server doesn't know about WSL and vice versa
4. **Push to share, Pull to receive** - GitHub coordinates everything

---

## Core Git Commands Explained

### Local Operations (No Network Required)

These commands work entirely on your local machine (Server or WSL):

#### `git add .`

**What it does:** Stages changed files for the next commit

```bash
git add .
# BREAKDOWN:
#   git add    = "Prepare these files for commit"
#   .          = "Everything in current directory and subdirectories"

# ALTERNATIVE - Stage specific files only:
git add com.inductiveautomation.perspective/views/ROL_Faceplates/Pump_101

# WHERE IT RUNS: Current machine only (WSL or Server)
# NETWORK: NO
# WHAT IT TOUCHES: .git/index (staging area)
```

**Real-world analogy:** Put items in shopping cart before checkout

**What happens internally:**
```
BEFORE git add .:

/home/gforde/PT_Exeter/
├── .git/
│   └── index (staging area - empty)
├── Motor_101/view.json  (NEW FILE - untracked)
└── Motor_102/view.json  (NEW FILE - untracked)

AFTER git add .:

/home/gforde/PT_Exeter/
├── .git/
│   └── index (staging area - now contains Motor_101, Motor_102)
├── Motor_101/view.json  (STAGED - ready for commit)
└── Motor_102/view.json  (STAGED - ready for commit)
```

---

#### `git commit -m "message"`

**What it does:** Creates a permanent snapshot of staged changes

```bash
git commit -m "Added Motor_101 and Motor_102 faceplates"
# BREAKDOWN:
#   git commit     = "Save a snapshot to version history"
#   -m             = "Message flag (provide message inline)"
#   "Added..."     = Commit message describing what changed

# WHERE IT RUNS: Current machine only
# NETWORK: NO
# WHAT IT CREATES: Permanent commit with unique ID (hash)
```

**Real-world analogy:** Take a photo and save it to your phone's album

**What Git records:**
```
Commit ID:  a1b2c3d4e5f
Author:     GMForde <george.forde@blackhawkautomation.com>
Date:       Sat Nov 16 19:15:00 2025 -0500
Message:    Added Motor_101 and Motor_102 faceplates

Files Changed:
  Motor_101/view.json      | 87 lines added
  Motor_102/view.json      | 87 lines added
  2 files changed, 174 insertions(+)
```

**Commit is now in LOCAL Git history (not on GitHub yet!)**

---

#### `git status`

**What it does:** Shows current state of working directory and staging area

```bash
git status

# Shows:
# - Untracked files (Git doesn't know about them yet)
# - Modified files (changed but not staged)
# - Staged files (ready to commit)
# - Current branch
# - Relationship to remote (ahead/behind GitHub)

# WHERE IT RUNS: Current machine only
# NETWORK: NO
```

**Example output:**
```
On branch master
Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)
        new file:   Motor_101/view.json
        new file:   Motor_102/view.json

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        Motor_103/view.json
```

---

#### `git log`

**What it does:** Shows commit history

```bash
git log                    # Full history
git log --oneline          # Condensed view
git log -5                 # Last 5 commits
git log --author="George"  # Commits by specific person
git log -- Motor_101/      # History of specific file/folder

# WHERE IT RUNS: Current machine only
# NETWORK: NO
```

**Example output:**
```
commit a1b2c3d4e5f (HEAD -> master)
Author: GMForde <george.forde@blackhawkautomation.com>
Date:   Sat Nov 16 19:15:00 2025 -0500

    Added Motor_101 and Motor_102 faceplates

commit f6e7d8c9b0a
Author: GMForde <george.forde@blackhawkautomation.com>
Date:   Fri Nov 15 14:30:00 2025 -0500

    Updated CLAUDE.md documentation
```

---

### Network Operations (Require Internet)

These commands communicate between Server ↔ GitHub ↔ WSL:

#### `git push`

**What it does:** Uploads local commits to GitHub

```bash
git push
# FULL COMMAND (implied): git push origin master
#   git push    = "Upload my commits"
#   origin      = "To the remote named 'origin' (GitHub)"
#   master      = "From local 'master' branch to remote 'master'"

# WHERE IT STARTS: Current machine (WSL or Server)
# WHERE IT GOES: GitHub remote repository
# NETWORK: YES - requires internet connection
```

**Real-world analogy:** Upload phone photos to iCloud

**What happens:**
```
BEFORE git push:
  Local (WSL):   [---*---*---*---NEW]  ← Your new commit
  GitHub:        [---*---*---*]         ← Missing new commit

git push executes...
  1. Connects to git@github.com:GMForde/PT_Exeter.git via SSH
  2. Uploads commit NEW
  3. Updates GitHub's master branch

AFTER git push:
  Local (WSL):   [---*---*---*---NEW]
  GitHub:        [---*---*---*---NEW]  ← Synced! ✅

Now available to:
  - Remote Server (can git pull)
  - Other developers (can git pull)
  - Visible on github.com web interface
```

---

#### `git pull`

**What it does:** Downloads commits from GitHub and merges into local repository

```bash
git pull
# FULL COMMAND (implied): git pull origin master
#   git pull    = "Download and merge commits"
#   origin      = "From the remote named 'origin' (GitHub)"
#   master      = "From remote 'master' branch to local 'master'"

# WHERE IT STARTS: Current machine
# WHERE IT GETS FROM: GitHub remote repository
# NETWORK: YES
```

**Real-world analogy:** Download photos from iCloud to your phone

**What happens:**
```
BEFORE git pull:
  GitHub:        [---*---*---*---NEW]  ← Has new commit
  Local (Server):[---*---*---*]         ← Missing new commit

git pull executes...
  1. Connects to GitHub
  2. Downloads commit NEW
  3. Merges into local repository
  4. Extracts files to working directory

AFTER git pull:
  GitHub:        [---*---*---*---NEW]
  Local (Server):[---*---*---*---NEW]  ← Synced! ✅

Files now on disk and available to Ignition Designer
```

---

#### `git clone`

**What it does:** Downloads entire repository for the first time

```bash
git clone git@github.com:GMForde/PT_Exeter.git
# Creates new directory with full copy of repository
# Only used once when setting up new machine

# WHERE IT RUNS: New machine being set up
# NETWORK: YES
```

**Use case:** Setting up a new developer's WSL environment

---

## Full Workflow Visualization

### Command Flow with Physical Locations

```
┌──────────────────────────────────────────────────────────────┐
│ LOCATION: WSL (Local Machine)                                │
│ /home/gforde/PT_Exeter/                                      │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ 1️⃣ Claude creates files:                                     │
│    Motor_101/view.json ← Written to WSL disk                │
│    Motor_102/view.json                                      │
│    Status: Git sees them as "untracked"                     │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ 2️⃣ git add .              ← EXECUTES HERE (WSL)             │
│    Scans: /home/gforde/PT_Exeter/                           │
│    Stages: Motor_101/, Motor_102/                           │
│    Status: STAGED (ready for commit)                        │
│    Network: NO                                              │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ 3️⃣ git commit -m "..."    ← EXECUTES HERE (WSL)             │
│    Creates snapshot with ID: a1b2c3d                        │
│    Saves to: .git/objects/ (local Git database)             │
│    Status: COMMITTED locally                                │
│    Network: NO                                              │
│                                                              │
└──────────────────────────────────────────────────────────────┘
                         ↓
                         ↓ git push ← NETWORK OPERATION
                         ↓
┌──────────────────────────────────────────────────────────────┐
│ LOCATION: GITHUB (Cloud)                                     │
│ github.com/GMForde/PT_Exeter.git                            │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ 4️⃣ git push                                                  │
│    Receives: Commit a1b2c3d from WSL                        │
│    Stores in: GitHub's Git database                         │
│    Status: Now on GitHub, visible to all                    │
│    Network: YES                                             │
│                                                              │
└──────────────────────────────────────────────────────────────┘
                         ↓
                         ↓ git pull ← NETWORK OPERATION
                         ↓
┌──────────────────────────────────────────────────────────────┐
│ LOCATION: REMOTE SERVER (Windows)                            │
│ C:\...\Ignition\data\projects\PT_Exeter\                    │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ 5️⃣ git pull               ← EXECUTES HERE (Server)           │
│    Fetches: Commit a1b2c3d from GitHub                      │
│    Extracts: Motor_101/, Motor_102/ to disk                 │
│    Status: Files on Server disk                             │
│    Network: YES                                             │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ 6️⃣ Ignition Gateway                                          │
│    Gateway → Projects → "Scan for changes"                  │
│    OR: Close/reopen Designer                                │
│    Motor_101, Motor_102 appear in Designer ✅               │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Workflows by Role

### Junior Developers (OVERVIEW)

**Project:** PT_Exiter_Overview (Sandbox)
**Goal:** Learn Ignition without Git complexity
**Git Exposure:** Minimal to none (automated)

#### Your Daily Workflow

```
MORNING:
1. Open Ignition Designer
2. Connect to PT_Exiter_Overview project
3. Start working on assigned faceplates/views

DURING THE DAY:
1. Create/modify views in Designer
2. Save changes (Ctrl+S)
3. Ignition automatically writes files to disk
4. Continue working - NO GIT COMMANDS NEEDED

END OF DAY:
1. Save all work
2. Close Designer
3. [AUTOMATED] Evening script commits your work
   OR senior developer reviews and commits for you
```

#### What's Happening Behind the Scenes

When you save in Designer, Ignition writes files like:
```
C:\Program Files\...\PT_Exiter_Overview\
  com.inductiveautomation.perspective\
    views\
      ROL_Faceplates\
        Pump_101\
          view.json  ← Your work saved here
```

Evening automated script runs:
```powershell
cd "C:\Program Files\...\PT_Exiter_Overview"
git add .
git commit -m "Daily work: $(Get-Date -Format 'yyyy-MM-dd')"
git push origin master
```

#### When Your Work Gets Promoted

If your Pump_101 faceplate is good:
1. Senior developer reviews your work in Designer
2. They cherry-pick your commit to DEV project
3. Your work now in production pipeline!

**You focus on learning Ignition. Git is handled for you.**

---

### Senior Developers (DEV/STAGE)

**Projects:** PT_Exeter_Test_12NOV (DEV), PT_Exeter (STAGE)
**Goal:** Production-quality development with full Git control
**Git Exposure:** Manual, frequent commits

#### Your Daily Workflow

##### OPTION A: Working via SSH from WSL (Recommended)

```bash
# MORNING: Get latest changes
ssh George@216.238.107.156
cd "C:/Program Files/Inductive Automation/Ignition/data/projects/PT_Exeter_Test_12NOV"
git pull origin master
exit

# Work in Designer all day...

# AFTERNOON: Commit a feature
ssh George@216.238.107.156
cd "C:/Program Files/Inductive Automation/Ignition/data/projects/PT_Exeter_Test_12NOV"
git status                                          # See what changed
git add com.inductiveautomation.perspective/views/ROL_Faceplates/Pump_*
git commit -m "Added Pump 101-105 for Tank Farm area"
git push origin master
exit
```

##### OPTION B: Working via RDP PowerShell

```powershell
# MORNING: Get latest changes
cd "C:\Program Files\Inductive Automation\Ignition\data\projects\PT_Exeter_Test_12NOV"
git pull origin master

# Work in Designer...

# AFTERNOON: Commit a feature
cd "C:\Program Files\Inductive Automation\Ignition\data\projects\PT_Exeter_Test_12NOV"
git status
git add .
git commit -m "Fixed Motor interlock logic in popup"
git push origin master
```

#### Best Practices

**Commit frequently:**
- After completing a feature
- Before breaking for lunch
- End of day minimum

**Write clear commit messages:**
```bash
# GOOD:
git commit -m "Added P_Pump faceplate with flow control and alarm integration"
git commit -m "Fixed Motor_101 interlock not resetting after E-stop clear"
git commit -m "Updated PID tuning parameters for better setpoint tracking"

# BAD:
git commit -m "stuff"
git commit -m "fixed it"
git commit -m "updates"
```

**Check before pushing:**
```bash
git status              # What changed?
git diff                # Show exact changes
git log -1              # Review your commit message
git push                # Push to GitHub
```

#### Promoting from DEV to STAGE

**Never merge directly!** Manual process:

1. Validate feature thoroughly in DEV
2. Test with operators
3. Document changes
4. Manually port to STAGE:
   - Export views from DEV Designer
   - Import into STAGE Designer
   - OR copy specific files
5. Test again in STAGE
6. Commit in STAGE:
```bash
cd "C:/Program Files/.../PT_Exeter"
git add .
git commit -m "Production release: Added Pump 101-105 (validated in DEV)"
git push origin master
```

---

### Automation Engineers (Claude Code)

**Projects:** Any (typically DEV or OVERVIEW for generation)
**Location:** WSL (Local Machine)
**Goal:** Bulk generation, refactoring, analysis
**Git Exposure:** Heavy, all local

#### Your Daily Workflow

```bash
# MORNING: Sync with latest from GitHub
cd ~/PT_Exeter_Test_12NOV
git pull origin master

# Work with Claude Code...
# Claude generates 20 valve faceplates

# COMMIT CLAUDE'S WORK:
cd ~/PT_Exeter_Test_12NOV
git status                                    # See what Claude created
git add com.inductiveautomation.perspective/views/ROL_Faceplates/Valve_*
git commit -m "Claude: Generated 20 valve faceplates (Valve_001 to Valve_020)"
git push origin master

# DEPLOY TO SERVER:
# Option A - Automated alias:
pull-dev     # Runs: ssh George@216.238.107.156 "cd '...' && git pull"

# Option B - Manual SSH:
ssh George@216.238.107.156 "cd 'C:/Program Files/.../PT_Exeter_Test_12NOV' && git pull origin master"

# TEST IN DESIGNER:
# RDP to server, open Designer, verify faceplates appear
```

#### Common Claude Code Scenarios

##### Scenario 1: Generate Multiple Similar Faceplates

```bash
cd ~/PT_Exeter_Test_12NOV
git pull

# Ask Claude: "Generate 20 pump faceplates named Pump_101 through Pump_120
#              based on the existing P_AIn template"

# Claude creates files...

git add com.inductiveautomation.perspective/views/ROL_Faceplates/Pump_*
git commit -m "Claude: Generated 20 pump faceplates for Tank Farm"
git push

# Deploy to server
pull-dev
```

##### Scenario 2: Bulk Refactor Style Classes

```bash
cd ~/PT_Exeter_Test_12NOV
git pull

# Ask Claude: "Update all Motor popup views to use new state-based style classes"

# Claude modifies existing files...

git status    # Shows 50 modified files
git diff      # Review changes
git add com.inductiveautomation.perspective/views/ROL_Popups/Motor/
git commit -m "Claude: Refactored Motor popups to use new state styling system"
git push

pull-dev
```

##### Scenario 3: Analyze Existing Code

```bash
cd ~/PT_Exeter_Test_12NOV
git pull

# Ask Claude: "Find all views that use deprecated HighPerformance style classes"

# Claude searches and reports, no commits needed
```

#### Best Practices for Claude Code Work

**Always pull before starting:**
```bash
git pull    # Get latest before Claude starts working
```

**Commit Claude's work with clear attribution:**
```bash
git commit -m "Claude: <description>"
```

**Test before promoting:**
1. Generate in DEV (WSL)
2. Push to GitHub
3. Pull to Server
4. Test in Designer
5. If good, manually port to STAGE

**Review Claude's changes:**
```bash
git status    # What files changed?
git diff      # Exact changes
```

---

## Common Scenarios

### Scenario 1: "I made changes in Designer, how do I commit them?"

**Location:** Remote Server (Windows)

```powershell
# Via PowerShell on Server:
cd "C:\Program Files\Inductive Automation\Ignition\data\projects\PT_Exeter_Test_12NOV"
git status                        # See what changed
git add .                         # Stage all changes
git commit -m "Your description"  # Commit
git push origin master            # Upload to GitHub
```

**OR via SSH from WSL:**

```bash
ssh George@216.238.107.156
cd "C:/Program Files/Inductive Automation/Ignition/data/projects/PT_Exeter_Test_12NOV"
git add .
git commit -m "Your description"
git push origin master
exit
```

---

### Scenario 2: "Claude generated files on WSL, how do I get them to the server?"

**Location:** WSL (Local)

```bash
# On WSL:
cd ~/PT_Exeter_Test_12NOV
git add .
git commit -m "Claude: Generated faceplates"
git push origin master

# Then on Server (via SSH):
ssh George@216.238.107.156 "cd 'C:/Program Files/.../PT_Exeter_Test_12NOV' && git pull origin master"

# OR use alias:
pull-dev

# Refresh Designer:
# Gateway → Projects → "Scan for changes"
# OR close/reopen Designer
```

---

### Scenario 3: "Someone else pushed changes, how do I get them?"

**Any location:**

```bash
# On WSL:
cd ~/PT_Exeter_Test_12NOV
git pull origin master

# On Server (via SSH):
ssh George@216.238.107.156 "cd 'C:/Program Files/.../PT_Exeter_Test_12NOV' && git pull origin master"

# On Server (via PowerShell):
cd "C:\Program Files\...\PT_Exeter_Test_12NOV"
git pull origin master
```

**In Designer:**
- Gateway → Projects → "Scan for changes"
- OR close and reopen Designer

---

### Scenario 4: "I want to see what changed in the last commit"

```bash
git log -1              # Show last commit details
git show                # Show last commit with full diff
git diff HEAD~1         # Compare current state vs previous commit
```

---

### Scenario 5: "I want to see who changed a specific file"

```bash
git log -- com.inductiveautomation.perspective/views/ROL_Popups/Motor/Popup/view.json

# Shows all commits that touched that file
# Includes WHO, WHEN, and commit message
```

---

### Scenario 6: "I accidentally committed the wrong files"

**If you HAVEN'T pushed yet:**

```bash
# Undo last commit, keep files on disk:
git reset --soft HEAD~1

# Now re-stage only the files you want:
git add correct-files-only/
git commit -m "Corrected commit"
```

**If you ALREADY pushed:**

```bash
# Revert the commit (creates new commit that undoes it):
git revert HEAD
git push
```

---

### Scenario 7: "Production broke, I need to rollback!"

**Emergency rollback (STAGE only):**

```bash
# On Server:
cd "C:\Program Files\...\PT_Exeter"

# Find last working commit:
git log --oneline -10

# Example output:
#   a1b2c3d (HEAD) Bad commit that broke things
#   f6e7d8c Last working version
#   ...

# Rollback:
git revert a1b2c3d    # Creates new commit undoing bad changes
git push origin master

# Restart Ignition or scan for changes
```

**Nuclear option (use with caution):**

```bash
git reset --hard f6e7d8c    # Go back to last working commit
git push --force origin master    # Force GitHub to match

# WARNING: This deletes history! Only use in emergencies
```

---

## Troubleshooting

### Problem: "Changes not appearing in Designer after git pull"

**Solution:**

1. **Scan for changes:**
   - Gateway Config → Projects → PT_Exeter → "Scan for changes" button

2. **Close/reopen Designer:**
   - Save all work
   - Close Designer completely
   - Reopen Designer
   - F5 refresh may not be enough

3. **Restart Gateway (last resort):**
```powershell
cd "C:\Program Files\Inductive Automation\Ignition"
.\stop-ignition.bat
.\start-ignition.bat
```

Wait 30-60 seconds for startup before opening Designer.

---

### Problem: "git push rejected - remote has changes"

**Cause:** Someone else pushed to GitHub while you were working

**Solution:**

```bash
# Pull their changes first:
git pull origin master

# If no conflicts, Git auto-merges:
git push origin master

# If conflicts appear:
# 1. Open conflicted files in text editor
# 2. Resolve conflicts (look for <<<<<<< markers)
# 3. Stage resolved files:
git add conflicted-file.json
git commit -m "Merged changes from GitHub"
git push origin master
```

---

### Problem: "I'm in the wrong project!"

**Always verify before pushing:**

```bash
pwd              # Check current directory
git remote -v    # Verify GitHub repository

# Expected outputs:
# OVERVIEW: origin  git@github.com:GMForde/PT_Exiter_Overview.git
# DEV:      origin  git@github.com:GMForde/PT_Exeter_Test_12NOV.git
# STAGE:    origin  git@github.com:GMForde/PT_Exeter.git
```

**If wrong:**

```bash
cd ~/PT_Exeter_Test_12NOV    # Go to correct project
# OR
cd ~/PT_Exeter               # Whichever is correct
```

---

### Problem: "Merge conflicts in view.json files"

**JSON merge conflicts are difficult!**

**Option 1: Recreate changes manually**
- Often faster than manually fixing JSON
- Review `git diff` to understand what changed
- Remake changes in Designer

**Option 2: Keep one version**
```bash
# Keep your version:
git checkout --ours conflicted-file.json

# Keep their version:
git checkout --theirs conflicted-file.json

git add conflicted-file.json
git commit -m "Resolved merge conflict"
```

**Prevention:** Coordinate with team, work on different views

---

### Problem: "SSH asking for password"

**Should be passwordless with SSH keys!**

**Check:**

```bash
# Verify SSH key exists:
ls -la ~/.ssh/id_ed25519*

# Test SSH connection:
ssh -T git@github.com
# Expected: "Hi GMForde! You've successfully authenticated..."

# Test server connection:
ssh George@216.238.107.156 "echo 'Connected!'"
```

**If prompting for password:**
- SSH key not configured properly
- See PHASE1_FIRST_DEVELOPER_SETUP.md for SSH setup

---

## Quick Reference

### Essential Commands

```bash
# Check status
git status

# Stage all changes
git add .

# Commit with message
git commit -m "Description"

# Upload to GitHub
git push

# Download from GitHub
git pull

# View history
git log --oneline -10

# See what changed
git diff

# Undo staging
git reset

# Check which project you're in
pwd && git remote -v
```

---

### Helpful Aliases (Add to ~/.bashrc)

```bash
# Quick project switching
alias goto-overview='cd ~/PT_Exiter_Overview'
alias goto-dev='cd ~/PT_Exeter_Test_12NOV'
alias goto-stage='cd ~/PT_Exeter'

# Remote pull commands
alias pull-overview='ssh George@216.238.107.156 "cd \"C:/Program Files/Inductive Automation/Ignition/data/projects/PT_Exiter_Overview\" && git pull origin master"'
alias pull-dev='ssh George@216.238.107.156 "cd \"C:/Program Files/Inductive Automation/Ignition/data/projects/PT_Exeter_Test_12NOV\" && git pull origin master"'
alias pull-stage='ssh George@216.238.107.156 "cd \"C:/Program Files/Inductive Automation/Ignition/data/projects/PT_Exeter\" && git pull origin master"'

# Verify which project you're in
alias check-project='pwd && git remote -v'

# Check all projects git status
alias check-all-projects='echo "=== OVERVIEW ===" && cd ~/PT_Exiter_Overview && git status && echo -e "\n=== DEV ===" && cd ~/PT_Exeter_Test_12NOV && git status && echo -e "\n=== STAGE ===" && cd ~/PT_Exeter && git status'
```

**Reload shell after adding:**
```bash
source ~/.bashrc
```

---

### Commit Message Guidelines

**Format:**
```
[Type]: Brief description (50 chars max)

Optional detailed explanation.
Can be multiple lines.

- Use bullet points if needed
- Explain WHY, not just WHAT
```

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `refactor:` Code restructuring
- `style:` Style/formatting changes
- `docs:` Documentation updates
- `test:` Testing changes
- `chore:` Maintenance tasks
- `Claude:` AI-generated code

**Examples:**
```bash
git commit -m "feat: Added P_Pump faceplate with flow control"
git commit -m "fix: Motor interlock not resetting after E-stop clear"
git commit -m "refactor: Updated all popups to use state-based styling"
git commit -m "Claude: Generated 20 valve faceplates for Tank Farm area"
```

---

### Emergency Contacts

**Git Issues:**
- George Forde: george.forde@blackhawkautomation.com

**GitHub Repository Issues:**
- Check: https://github.com/GMForde/PT_Exeter/issues

**Ignition Designer Issues:**
- See: CLAUDE.md for Ignition-specific troubleshooting

---

## Additional Resources

- **CLAUDE.md** - Full project architecture and Claude Code guidance
- **PHASE1_FIRST_DEVELOPER_SETUP.md** - New developer onboarding
- **Git Documentation** - https://git-scm.com/doc
- **GitHub SSH Setup** - https://docs.github.com/en/authentication/connecting-to-github-with-ssh

---

**Last Updated:** 2025-11-16
**Version:** 1.0
**Maintained by:** George Forde

