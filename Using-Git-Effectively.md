In this section we take a whistle-stop tour of how to use Git effectively to contribute to the SoA project. We both introduce you to the commands to use, and define our standards regarding branching and creating PRs.

We use the following Git model (don't worry if it looks complex as a newcomer, the information that follows will clarify it a lot, and you'll only need to interact with one small part at a time at first):

<img src="https://camo.githubusercontent.com/7f2539ff6001fe7700853313e7cdb7fd4602e16a/68747470733a2f2f6e7669652e636f6d2f696d672f6769742d6d6f64656c4032782e706e67" alt="Effective Git Model" data-canonical-src="https://nvie.com/img/git-model@2x.png" width="600px">

This will be useful to reference throughout reading this document and even in the future to keep in mind best practices of using Git!

## Branches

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





# **THIS IS ALL OUTDATED**
## Fetching
To grab all the branches from the remote so that you can test and contribute to your peer's branches, use:

`git fetch --all`

Then make sure they are up to date with:

`git pull --all`

This will pull all refs onto your machine. To see a list of branches, use:

`git branch -a`

Branches that you do not have a local copy of are red and are probably prepended with /remote/origin/. You can checkout a specific branch with:

`git checkout -b branchName`

For example:

`git checkout -b remote/origin/testBranch`

# Updating Submodules

If you would like to update the submodules for SoACode, use the command:

`git submodule update --recursive`

# Pulling
To get the most recent changes from your branch, run the command:

`git pull`

To get the most recent changes from the remote develop branch, run the command:

`git pull origin develop`

If you get any conflicts, be sure to fix them and then commit the fix.

# Adding Files

To add files to the repository to be tracked, use:

`git add filename`

# Removing files

To remove a file from the repo and delete it use:

`git rm filename`

To remove a file from the repo but keep a local copy use:

# Committing
When you are ready to commit your changes, simply run the command
`git commit -am "your commit message"`

# Pushing
To push your changes to the remote branch, if it is your first commit on mybranch, use:

`git push --set-upstream origin mybranch`

Otherwise, use:

`git push origin mybranch`

# Pull Requests
When you are ready to merge your changes with the develop branch, simply make a pull request by clicking the pull request button on the github page.
> https://help.github.com/articles/using-pull-requests/
