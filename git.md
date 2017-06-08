## CONCEPTS.
 - When you make changes to your repo, git notices that a file has changed but won't do anything with it (like adding it in a commit).
 - To add a file to a commit, you first need to add it to the staging environment.
 - Once you've used the **git add** command to add all the files you want to the staging environment, you can then tell git to package them into a commit.
 - When you have changes in a branch off of master, you can open a PULL REQUEST.
PULL REQUEST show diffs of the content from both branches. The changes, additions, and subtractions are shown in green and red.
By using GitHub’s '@mention system' in your pull request message, you can ask for feedback from specific people or teams
1. pull request 
2. select branches
3. show diff
4. CREATE PULL REQUEST
5. comments
6. MERGE PULL REQUEST > CONFIRM MERGE > DELETE BRANCH.


## RUN.
**git init** --> to initialize a git repository in the root of the folder.

**git status** --> see which files git knows exist.

**git add <filename>** --> add a file to the staging environment.

**git commit -m "Your message about the commit"**

**git checkout -b \<my branch name\>** --> This command will automatically create a new branch and then 'check you out' on it, meaning git will move you to that branch, off of the master branch.

**git branch** --> information of branches in project. The branch name with the asterisk next to it indicates which branch you're pointed to at that given time.

