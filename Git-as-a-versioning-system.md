# What is Git

By far, the most widely used modern version control system in the world today is Git. Git is a mature, actively maintained open source project originally developed in 2005 by Linus Torvalds, the famous creator of the Linux operating system kernel. A staggering number of software projects rely on Git for version control, including commercial projects as well as open source. Developers who have worked with Git are well represented in the pool of available software development talent and it works well on a wide range of operating systems and IDEs.

## Version control with Git
Git is the best choice for most software teams today. While every team is different and should do their own analysis, here are the main reasons why version control with Git is preferred over alternatives:

###  Git is good
Git has the functionality, performance, security, and flexibility that most teams and individual developers need. These attributes of Git are detailed above. In side-by-side comparisons with most other alternatives, many teams find that Git is very favorable.

### Git is a de facto standard
Git is the most broadly adopted tool of its kind. This makes Git attractive for the following reasons.

Vast numbers of developers already have Git experience and a significant proportion of college graduates may have experience with only Git. While some organizations may need to climb the learning curve when migrating to Git from another version control system, many of their existing and future developers do not need to be trained on Git.

###  Criticism of Git
One common criticism of Git is that it can be difficult to learn. Some of the terminology in Git will be novel to newcomers and for users of other systems, the Git terminology may be different, for example, revert in Git has a different meaning than in SVN or CVS. Nevertheless, Git is very capable and provides a lot of power to its users. Learning to use that power can take some time, however, once it has been learned, that power can be used by the team to increase their development speed.

##  What is a Git repository?
A Git repository is virtual storage of your project. It allows you to save versions of your code, which you can access when needed. 

### Initializing a new repository: git init
To create a new repo, you'll use the git init command. git init is a one-time command you use during the initial setup of a new repo. Executing this command will create a new .git subdirectory in your current working directory. This will also create a new master branch. 

### Cloning an existing repository: git clone
If a project has already been set up in a central repository, the clone command is the most common way for users to obtain a local development clone. Like git init, cloning is generally a one-time operation. Once a developer has obtained a working copy, all version control operations are managed through their local repository.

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