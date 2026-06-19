This repository is designed to help you learn Git and GitHub. You can find this course at: “https://www.codedex.io/git-github”

# 1-Introduction
GitHub is a tool for storing different versions of code and documents.
Open the Terminal on a Mac or the Command Prompt on Windows:
Type “git --version”.
If nothing is displayed, Git is not installed.
Visit “https://brew.sh/” to install HomeBrew before installing Git.
If Git is installed, something like “git version 2.39.3” will be displayed.

# 2-First Repository
Create a GitHub account.
Create a public repository, but without a README.md file.

# 3-Git Commands
To upload our code, we need to work with two different repositories:
The local and the remote repository.
Use the terminal to create a folder on your computer, e.g., /Users/username/Learning.
Navigate to the new folder.
Use “git init” to initialize a new local Git repository.
The output will be /Users/username/Learning/.git
Now we need to connect the local repository to the remote repository.
git remote add origin https://repourl
    - add: Adds a new remote connection.
    - origin: Assigns a nickname to the URL of the remote repository (origin is a common name).
	- https://repourl: Placeholder for the URL of the remote repository.
Now we need a branch to push our code.
Type “git branch -M main”.
The “-M” stands for “move” or “rename”.
The Terminal should now display something like the following: