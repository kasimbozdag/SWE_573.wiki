
## Git Basics
**git init directory**: Create empty Git repo in a specified directory. Run with no arguments to initialize the current directory as a git repository

**git clone repo**: Clone repo located at repo onto the local machine. The original repo can be located on the local filesystem or on a remote machine via HTTP or SSH.

**git add directory**: Stage all changes in a directory for the next commit. Replace directory with a file to change a specific file.

**git commit -m "message"**: Commit the staged snapshot, but instead of launching a text editor, use the message as the commit message.

**git status**: List which files are staged, unstaged, and untracked.

**git log**: Display the entire commit history using the default format. For customization see additional options.

**git diff**: Show unstaged changes between your index and working directory.

**git branch**: List all of the branches in your repo. Add a branch argument to create a new branch with the named branch.

**git checkout -b branch**: Create and check out a new branch named branch. Drop the -b flag to check out an existing branch.

**git merge branch**: Merge branch into the current branch.

**git pull remote** : Fetch the specified remote’s copy of current branch and immediately merge it into the local copy.

**git push remote branch** : Push the branch to remote, along with necessary commits and objects. Creates named branch in the remote repo if it doesn’t exist.