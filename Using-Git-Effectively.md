In this section we take a whistle-stop tour of how to use Git effectively to contribute to the SoA project. We both introduce you to the commands to use, and define our standards regarding branching and creating PRs.

We use the following Git model (don't worry if it looks complex, the information that follows will clarify it a lot, and you'll only need to interact with one small part at a time at first):

<img src="https://camo.githubusercontent.com/7f2539ff6001fe7700853313e7cdb7fd4602e16a/68747470733a2f2f6e7669652e636f6d2f696d672f6769742d6d6f64656c4032782e706e67" alt="Effective Git Model" data-canonical-src="https://nvie.com/img/git-model@2x.png" width="600px">

_TODO: Find the appropriate credits to give for this image._

This will be useful to reference throughout reading this document and even in the future to keep in mind best practices of using Git!

Contents:
* [Branches](#branches)
* [Fetching Updates](#fetching-updates)
* [Pulling from Remote Repositories](#pulling-from-remote-repositories)
* [Preparing a Commit](#preparing-a-commit)
* [Handling Commits](#handling-commits)
* [Pull Requests](#pull-requests)

# Branches

### Branching Standards

Branches should be named in the format `CATEGORY/{ISSUE-ID_}NAME` - note that the issue ID is optional on the basis of a branch being based on a comment made in an issue.

For example, `feature/ca_physics` could be a branch in which someone was writing the cellular automata physics for sand blocks. Another example would be `improvement/21_wso_detection` where this is a branch dedicated to improving an existing system, and in this case has an associated issue number (21) which corresponds to likely a comment made regarding the WSO detection algorithm.

In general, the categories that are recommended are:
* `feature/NAME` [`feature/ca_physics`]: for features of either the engine or game;
* `improvement/{ISSUE-ID_}NAME` [`improvement/21_wso_detection`]: for improvements to existing systems or code;
* `bugfix/{ISSUE-ID_}NAME` [`bugfix/underground_lighting`]: for bug fixes to a given system.

Branches MUST be limited to the scope of their name, so that PRs can remain sane and the git history is easy to sort through. For example a feature branch should be dedicated to just implementing that feature, if something it depends on is missing or broken, then make a new branch to deal with that make a PR for that then merge it into your feature branch. Likewise improvement branches should only improve the system or code they are targeting, and bugfixes should only fix the bug they are targeting.

### Creating a Branch

To create a branch you can call:
```
git branch CATEGORY/{ISSUE-ID_}NAME
```
then you may checkout that branch (so that your following changes will be committed to that branch) using:
```
git checkout CATEGORY/{ISSUE-ID_}NAME
```

Alternatively, you can do both in one line using:
```
git checkout -b CATEGORY/{ISSUE-ID_}NAME
```

### Listing Branches
To list all branches locally and remotely, you can use:
```
git branch -a
```
Alternatively, to just list your local branches, you can use:
```
git branch -l
```
You can then use `git checkout` to change over to any of those listed branches.

### Deleting Branches
If you no longer want a branch, or you've successfully made a pull request and that request has been accepted, you can delete your branch, to do that you have to delete it locally and remotely separately:
```
git checkout develop  # Make sure you're not on the branch you're about to delete.
git push -d origin BRANCH_NAME  # Deletes the remote branch.
git branch -d BRANCH_NAME  # Deletes the local branch.
```

### Undeleting Branches
What if you ever delete a branch you didn't want to? Ideally you don't do this, but there is a not-so-simple way to get deleted branches back:
```
git fsck --lost-found
ls .git/lost-found/commit/ | xargs git log > commitlog.txt
# commitlog.txt is right in the directory you have ran these commands from (which should be
# the top directory of your local repository.
# Look through commitlog.txt to find the last commit of the branch you want to undelete and
# get its commit ID.
git checkout -b BRANCH_NAME COMMIT_ID
```
BRANCH_NAME can be whatever you want to call the branch and COMMIT_ID must be the ID of the last commit of the branch you want to undelete. Commit IDs typically look like `c683e4b53378ce1e08613916af125a2b735d2f37`, though sometimes they are shortened to just 8 or so digits: `c683e4b5`.

An alternative method is to use `git reflog`:
```
git reflog
# Find the last commit of the branch you want to undelete and note its ID on the left-side of its line.
git checkout -b BRANCH_NAME COMMIT_ID
```
This approach may be less useful if the branch was deleted a long while back.

The changes of the last commit on the branch will be unstaged so you will have to commit them again.

# Fetching Updates
To get updates without applying those changes, you can use the command:
```
git fetch        # For just your current branch
git fetch --all  # For all branches
```
To get updates and applying their changes, you can use the command:
```
git pull        # For just your current branch
git pull --all  # For all branches
```

# Pulling From Remote Repositories
To get the most recent changes from the develop branch of the Regrowth Studios repository, run the command:
```
git pull regrowth develop   # If you called the Regrowth Studios repository remote URL something else, use that instead of "regrowth".
```
If you get any conflicts, be sure to fix them and then commit the fix.

Likewise you can do this for any branch on the Regrowth Studios repository, or any other public fork of that repository as long as you add the necessary remote using:
```
git remote add REMOTE_NAME https://github.com/USERNAME/SoACode-Public.git  # Or Vorb.git, or SoAGameData.git
```

# Preparing a Commit
A commit is a group of changes in any number of files which can be described by the same message. For example, a commit might be you having gone through three different files and fixed some documentation of functions. To make your first commit, you need to first _stage_ files for the commit.

### Git Status
Before you do that, let's see what files you have changed. To do this, we use:
```
git status
```
This will print a few lines, with a list in green of staged files (likely none if you are reading this) and a list in red of modified, deleted, or newly added files that are unstaged.

### Adding Files
We want to now stage a bunch of those files in the red list. For each file you want in your first commit, use:
```
git add PATH/TO/FILENAME
```
If you've been working in one file a lot, and want to split the changes you've made into multiple commits (which is a good idea often), you can use the `-p` argument like so:
```
git add -p PATH/TO/FILENAME
```
Which let's you step through 'hunks' of the file and stage or ignore each in turn, once you're done you'll have the parts you staged ready to commit and the other changes left unstaged for a later commit. Extra documentation on this can be found [here](https://stackoverflow.com/questions/1085162/commit-only-part-of-a-file-in-git).

### Removing files
But wait! What if you've added a file you didn't mean to? No worries, you can just as easily unstage a file:
```
git reset HEAD PATH/TO/FILENAME
```
Note that here HEAD is precisely what you should be writing - it shouldn't be substituted for something else.

### Committing
Awesome, you're read to make your first commit! To do so, we write:
```
git commit -m "YOUR COMMIT MESSAGE"
```
A shortcut you can use if you want to commit all files at once is:
```
git commit -am "YOUR COMMIT MESSAGE"
```
which automatically stages every file that has been added/deleted/modified since your last commit.

# Handling Commits

### Pushing Commits
NOTE: before pushing be careful to know that you won't immediately want to undo the changes you've made - it's easier to do that locally before any push is made. 

To push your commits to your remote repository on GitHub, you can use:
```
git push
```
However, if this is the first set of commits your are pushing from a new local branch, you need to give that branch a remote target branch. To do that, use:
```
git push --set-upstream origin BRANCH_NAME
```
where BRANCH_NAME should ideally be the same as your local branch name.

### Resetting Commits
Oh no, did you not want that commit? No trouble, git makes it easy to reset local commits too! Just run:
```
git reset HEAD~1   # If you want to reset more than one commit, change 1 to the number of most recent commits you wish to reset.
```
This takes all the changes of your last commit, and unstages them so they appear in `git status` once more.

You're now free to make the necessary changes and then commit them alongside your previous changes.

If you had pushed the bad commit already, you're still not yet out of luck! You can use:
```
git push origin BRANCH_NAME --force
```
to force the branch "BRANCH_NAME" to look the same as your local commit history (which basically means you end up having reset the commit locally and remotely).

### Reverting Commits
If a change you've made is bad, enough that you'd rather just make it disappear, you can use:
```
git revert COMMIT_ID
```
where COMMIT_ID is the ID given to the commit you wish to revert. This will apply a new commit to your current branch that does precisely the opposite set of modifications the commit you are wanting to revert made. You then push this revert patch and done, it's like that bad commit never existed!

### Finding Commit IDs
You can find the ID of a commit you have pushed by looking on GitHub at the Commits page of your repository - the IDs are on the right-side of each commit message.

An alternative, and often easier, way to do so is to use:
```
git log
```
which lets you navigate through a list of recent commits you have locally, with their IDs listed. (Hit 'q' to escape this list!)

# Pull Requests
See the [Pull Requests](https://github.com/RegrowthStudios/SoACode-Public/wiki/Pull-Requests) page for details on how to make your first pull request!
