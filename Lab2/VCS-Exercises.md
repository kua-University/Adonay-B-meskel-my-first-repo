Topic 1: Version Control Systems (VCS)

1. Introduction

A Version Control System (VCS) is a tool that tracks changes made to files over time. It allows developers to manage different versions of their projects and collaborate with others.

Git is a distributed version control system, while GitHub is an online platform used to host Git repositories and support collaboration.

2. Git Configuration

Before using Git, developers configure their identity:

git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

To verify the configuration:

git config --list

3. Creating a Local Repository

The following commands create a new Git repository:

mkdir my-first-repo
cd my-first-repo
git init

A README file can then be created and tracked:

git status
git add README.md
git commit -m "Initial commit"

4. Connecting to GitHub

After creating a repository on GitHub, connect the local repository and upload the files:

git remote add origin <repository-url>
git push -u origin main

This makes the local project available on GitHub.

5. Branching and Collaboration

Branches allow developers to work on different features without directly changing the main branch.

Create a new branch:

git checkout -b feature-add-content

After making changes:

git add .
git commit -m "Add new content"
git push origin feature-add-content

A Pull Request (PR) can then be opened on GitHub so other developers can review the changes before merging them into the main branch.

6. Updating the Local Repository

To switch back to the main branch and download the latest changes:

git checkout main
git pull origin main

7. Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes made to the same part of a file.

To resolve a conflict:

1. Open the file containing the conflict.
2. Review the competing changes.
3. Edit the file to keep the correct content.
4. Stage and commit the resolved file.

git add .
git commit -m "Resolve merge conflict"

8. Conclusion

This exercise introduces the basic Git workflow, including repository creation, configuration, commits, branching, pushing changes, and collaboration through Pull Requests. These concepts help developers manage projects efficiently and work together.
