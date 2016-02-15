# Git: A Version Control System

Git is a versioning system that functions across various operating systems. Git allows the user to keep track of the different versions of a project, and restore to a previous version whenever necessary. Moreover, Git allows these to be done by more than one users, providing tools for orchestration of the actions of different users. Git also allows the users to create different branches (parallel versions) of a project, which allows them to work on the separate issues regarding a project, which can later be merged. Other services based on Git (such as GitHub) provide extra functions on issues such as documentation as well as hosting for remote repositories.

## How Git works: Initialization and creating repositories

In order to start tracking a folder (which presumably includes the contents of the user’s project or projects), the command git init is used in the said folder. This creates what is called a “repository”, a group of files and folders that is tracked by git. As of yet, this is a “local” repository, that is a repository that exists only on the local machine. Git allows the user to create a copy of this repository (including the version history – more on this later) on another folder, with the command **git clone \<address of the source repository\> \<destination\>**. The address could either be the address of a repository on the local machine, or it could be one situated on a remote server. Before going onto the details of the shared working of the Git system, more detail on how version control happens in Git will be given.

## How Git works: Adding files, committing changes

To keep track of the changes made on the files in the repository, Git expects the changes to be “committed” – that is, explicitly declared to be updated. Before committing however, the files to be committed need to be added to the index, an action called “staging”. Index is a temporary field where the files whose changes are to be committed are specified (be them new files or files existing/committed before). In order to stage a file or directory, the user needs to enter the **command git add \<file or directory\>** (if no file or directory is specified, all contents of the current folder is staged.) After this, the user can use the command **git commit –m \<message\>**. This command commits all the staged files. This means that the files in the repository are updated with the staged versions of the files, and these versions enter into project history. They are being recorded and can be accessed any time in the future. Every commit action requires a message – which should be used to describe the changes implemented in the current commit. The user can skip explicit staging and commit changes in all files in the directory by using the command with the additional -a parameter: **git commit –am \<message\>**.

Note that the staging and committing operations described above are completely local, even if the local repository is the clone of a shared project residing in a remote server. If the current project is a local project, then the actions described above, namely editing, staging, and committing of the files comprises whole life cycle of a Git controlled project. However, these changes naturally need to be synchronized when the user is working on a shared project.

## How Git works: Synchronization with a remote repository

In order to synchronize with a remote repository, first the user needs to add a remote connection. **git remote \<name\> \<url\>** command creates a remote connection to a url, and a name is assigned to this connection. Name of the existing remote connections can be seen by git remote command. **git remote -v** command shows name and url of connections. **git remote rm \<name\>** command deletes a connection. 

After a remote connection is added, a local copy of repository in remote connection can be made by **git pull \<name\> \<branch_name\>** command. When both the user’s local repository and remote repository has changed, this command also merges both repositories rather than just taking a local copy of remote repository. (Branching and merging will be explained in more detail below).

When some changes have been made in local repository, and corresponding staging and committing operations have been done, this affects only the local repository. When the user wants to update the content in the remote repository, the command **git push \<remote\> \<branch\>** needs to be used. This command exports commits in specified branch to remote repository. Since this command may overwrite changes, it must be used with caution.

## How Git works: Branching and merging

### Branching:

During the development of a project, a lot of commits are made. It can be thought as that this commits creates a line (of work). Each branch represents an independent line.

In the picture below, the branch that consists of yellow commits represent the current ready version of project, which is called master branch. When one user wants to add a new feature to project or make a bug fix, he/she can create a new branch and makes the changes there. The changes in a branch do not affect others. In this way, many features can be developed at the same time and if any of them get stuck, it has no adversary effects on the rest of the project.

![](http://i67.tinypic.com/2narzon.png)

git branch command lists branches in a repository. **git branch \<branch_name\>** creates a new branch. If a project has more than one branches, the branch where you want to work on can be select by **git checkout \<branch_name\>** command. **git branch -d \<branch_name\>** deletes a branch and **git branch -D \<branch_name\>** is force delete command, which allows you to delete a branch even if it includes changes that are not merged yet. Merging is explained below.

### Merging:

Let’s assume a user working on the master branch decides to try out a new feature. In order to avoid risking the code on the master branch, the user creates a new branch. The user then uses the checkout command to switch to that branch. User works on the new branch and does a number of commits. After a while, satisfied with the results, the user wants to integrate these changes into the master branch. At this point, the user needs to “merge in” the new branch into the master branch (however, note that merging can also be between two non-master branches). Then the user needs to checkout to the master branch, and use the command **git merge \<branch_name\>** to integrate the changes made in the new branch (the target branch, addressed by the argument \<branch_name\>) into the master branch. After this, the user can keep or remove the other branch.

Git has two algorithms for the merging operation. These are the fast-forward merge and the 3-way merge. Following the example in the previous paragraph, if the changes were only made to the new, target branch, while the master branch stayed the same, merging can be done by a fast-forward merge, which just applies the changes made in the target branch to the current branch. If branches diverged, that is, different changes were made on both branches, then Git uses 3-way merge algorithm for merging, which combines the changes made on the two branches. Note that in either case, the target branch stays unchanged, while the changes are applied to the current branch (the master branch in this example).

If there is a conflict, that is, the current branch and the target branch have made some changes on same part of the same file, Git cannot figure out how to merge and stops. When this situation occurs, **git status** commands shows which files need attention to be resolved. After fixing those files (that is, getting rid of the differences in the relevant sections), they need to be added and committed. After that, two branches become ready to be merged.

## How Git works: Restoring previous versions

During the development process of a project, many commits are made. **git log —onefile** command shows the commits made previously. For each commit, there is a line which consists of an id for that commit and a message that is written while committing that changes. When a user wants to see what the project looked like at the time, **git checkout \<commit_id\>** command makes the user’s current working directory exactly the same as the commit specified id. Since no change made here will be saved in repository, the user is free to do anything here and play around with the project. When the user desires to revert to the latest version of the project, git checkout master command updates user’s working directory. 

When a user wants to undo a number of commits and to continue from a previous version of the project, **git revert \<commit_id\>** adds the commit that the user wanted to move on as another new commit. So, the user can continue from the previous commit he/she wanted and the commits in between are not lost. Apart from revert, **git reset** and **git clean** commands serve similar functions; however, they are not safe since the commits in between are lost.

Git also allows acquiring of a single file from a commit instead of the whole working directory. **git checkout \<commit_id\> \<filename\>** command gets the file from the specified commit. Unlike **git checkout \<commit_id\>** , this affects current working directory. 

Please see the websites provided in the references for more information on Git version control system, including the official web site for Git and GitHub. 

## References

Dudler, Roger. “git – the simple guide”. GitHub Pages. GitHub, Inc, 2016. Web. 14 February 2016. \<http://rogerdudler.github.io/git-guide/\>

Git. n.p., n.d. Web. 14 February 2016. \<https://git-scm.com/\>

“Git Beginner’s Guide for Dummies | Backlog”. Backlog – Online project management software and collaboration tool. Nulab, Inc., 2016. Web. 14 February 2016. \<http://backlogtool.com/git-guide/en/\>

GitHub – Where software is built. GitHub, Inc, 2016. Web. 14 February 2016. \<https://github.com/\>

“GitTutorials and Training | Atlassian Git Tutorial” Software Development and Colloboration Tools | Atlassian. Atlassian, 2016. 14 February 2016. \<https://www.atlassian.com/git/tutorials/\>