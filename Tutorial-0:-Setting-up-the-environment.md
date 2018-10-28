# What's this?

This is a **tutorial** to get you via the installation and working with basic software engineering tools:
1. Git
2. Java
3. Eclipse
4. Maven

Here is what you should do to get started:

1. Install Ubuntu/Linux (you can use Windows or Mac, but this would be your own responsibility, e.g., if we see CRLF in the code, it is going to be your problem. If you do not know what CRLF is, or why it is a problem, you **must** use Linux.)

2. Install Java JDK; you must use OPENJDK 11: `$ sudo apt-get install openjdk-11-doc openjdk-11-jdk openjdk-11-jre`

3. Install [Eclipse SimRel 2018‑09](https://www.eclipse.org/downloads/); make sure you choose Eclipse for Java developers.

4. Install git: `sudo apt-get install git`

5. Read the section "What is version control?" below

6. Clone this repository: `https://github.com/SpartanRefactoring/fluent.ly.git`

7. Install maven (in case not installed): `sudo apt-get install maven`

8. Import `fluent.ly` into Eclipse: import -> existing maven project -> then choose the directory

9. After the import is done, make sure the project pass all the unit tests by right click on the project folder in eclipse -> run as -> junit test

**Note, we will not grade this first assignment but we expcect you all to arrive to class on Wednesday after completing all the above stages**

# What is version control?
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
- Clone repository:
  - git clone --repository url
- Modify files in your working directory.
- Stage the files, adding snapshots of them to your staging area.
- Commit, which takes the files as they are in the staging area and stores that snapshot permanently to your Git directory.

**3. Inspect repository**
- git status --List which files are staged, unstaged, and untracked
- git log     --Display committed snapshots
- git tag     -- Create tag