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

Local Repository:
![local repository](http://rogerdudler.github.io/git-guide/img/trees.png)


## RUN.
[git docs](https://git-scm.com/docs/)

**git init** --> to initialize a git repository in the root of the folder.

**git status** --> see which files git knows exist.

**git add <filename>** --> add a file to the staging environment.

**git commit -m "Your message about the commit"**

**git checkout -b \<my branch name\>** --> This command will automatically create a new branch and then 'check you out' on it, meaning git will move you to that branch, off of the master branch.

**git checkout master** --> switch branches back to the master branch.

**git checkout -f** --> it will discard any local changes which are not committed in ALL branches and master.

**git branch** --> information of branches in project. The branch name with the asterisk next to it indicates which branch you're pointed to at that given time.

**git branch -d the_local_branch** --> delete local branch.

**git push origin yourbranchname** --> push the commit in your branch.
"_origin_" is essentially shorthand for the remote repository's URL. So, to push your changes to the remote repository, you could've used either the command: git push git@github.com:git/git.git yourbranchname or git push origin yourbranchname

@git > commits --> you can see the HASH CODE of the commit (unique id of the commit).It's useful for referring to specific commits and when undoing changes (use the **git revert <hash code number>** command to backtrack). See commit hashcode:
git log --pretty=format:'%h' -n 1

**git pull origin master** --> get the most recent changes that you or others have merged on GitHub on master branch.

**git clone <repo url>** --> will download the master branch of the remote central repository in the location where you have executed the git clone.
