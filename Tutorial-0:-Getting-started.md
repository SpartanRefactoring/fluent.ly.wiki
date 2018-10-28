# What's this?

This is a **tutorial** to get you going into working with basic software engineering tools:
1. Issue management
2. Version management
3. Standardization
4. Developer/client relationship
3. IDE.

Here is what you should do to get started:

1. Install Ubuntu/Linux (you can use Windows or Mac, but this would be your own responsibility, e.g., if we see CRLF in the code, it is going to be your problem. If you do not know what CRLF is, or why it is a problem, you **must** use Linux.)

3. Install Java JDK; you must use OPENJDK 11

`$ sudo apt-get install openjdk-11-doc openjdk-11-jdk openjdk-11-jre`

2. Install [SimRel 2018‑09](https://www.eclipse.org/downloads/); make sure you choose Eclipse for Java developers.

4. Install `git`
`sudo apt-get install git`





(a **sprint** is part of the **agile** lingo)
# What will you learn?

**Terms** you will know by the end of this tutorial 
1. Issue management: 
- Open and close operation 
- Issues and issue numbers
- Kinds of issues, and their lifecycle 
- Assignment to assignees
- Milestones and labels
- The backlog
  1. Version management:
- VCS = Version control system
- Distributive VCS 
- `git` / steps in time
- commit and commit message
- branch and merge
  1. Standardization: 
- Formatting
- Code cleanup
- Spartanization
- Signature
# Handins
1. Trace of the workout through the tutorials
2. In general, everything you do, each commit, comment and issue, contribute to your karma (some contributions are negative)
# What is version control
- Software tools that help a software team manage changes to source code over time.
# Basic Git Workflow

**1. New Git repository**
- Create a new Git repository
  - git init
- Configure your Git installation
  - git config --global user.name <name>
  - git config --global user.email <email>
  - git config --system core.editor <editor>
  - git config --list
- Create/Edit files
  - git diff --verify changes

**2. Existing Git repository**
- Clone repository.
- Modify files in your working directory.
- Stage the files, adding snapshots of them to your staging area.
- Commit, which takes the files as they are in the staging area and stores that snapshot permanently to your Git directory.

**3. Inspect repository**
- git status --List which files are staged, unstaged, and untracked
- git log     --Display committed snapshots
- git tag     -- Create tag