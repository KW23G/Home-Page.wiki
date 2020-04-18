# The most important GIT commands in the terminal:

### 0. Some important information about git and github:
* Git is a version-control-system, GitHub is a website on which you can save your Repositories.

### 1. Creating a new Repository:
* `mkdir [project-name]`: make the project directory on your computer
* `cd [project-name]`, `git init`: initialize your directory as a git-repository
* `touch README.md`: create a README file (and edit it)
* `git add [file-name]`: add the file in your directory (so that you can commit changes in them)
* `git stage [file-name]`: stage the file, so that you can commit its changes
* `git commit -m "[commit-message]"`: commit the staged changes
* `git remote add [remote-name; usually 'origin'] [Repo-url; something like 'https://github.com/[username]/[repo-name].git']`: create a remote called [remote-name] (for that you have to create a Repository on GitHub first)
* `git push -u [remote-name] master`: look at '4. Pushing, Pulling'

### 2. Branches:
* When you create a new Repository, there is always one branch called 'master'
* `git branch`: get a list of all branches (there's a star in front of the current branch)
* `git branch [new-branch-name]`: create new branch
* `git checkout [branch-name]`: change current branch to [branch-name]

### 3. Staging, committing:
blablabla

### 4. Pushing, pulling:
* You **should** have a remote to push and pull commits.
* `git push -u [remote-name] [branch-name]`: push your commits in branch [branch-name] to remote [remote-name]
* `git pull [remote-name] [branch-name]`: get the new commits from branch in remote





