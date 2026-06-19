This repository is designed to help you learn Git and GitHub. You can find this course at: https://www.codedex.io/git-github

# 1-Introduction
1. GitHub is a tool for storing different versions of code and documents.
2. Open the Terminal on a Mac or the Command Prompt on Windows:
3. Type “git --version”.
4. If nothing is displayed, Git is not installed.
5. Visit https://brew.sh/ to install HomeBrew before installing Git.
6. If Git is installed, something like “git version 2.39.3” will be displayed.

# 2-First Repository
1. Create a GitHub account.
2. Create a public repository, but without a README.md file.

# 3-Git Commands
1. To upload our code, we need to work with two different repositories:
2. The local and the remote repository.
3. Use the terminal to create a folder on your computer, e.g., /Users/username/Learning.
4. Navigate to the new folder.
5. Use git init to initialize a new local Git repository.
6. The output will be /Users/username/Learning/.git
7. Now we need to connect the local repository to the remote repository.
8. git remote add origin https://repourl
9. Now we need a branch to push our code.
10. Type git branch -M main.
11. The -M stands for move or rename.
12. The Terminal should now display something like the following: