
# Git

You will find Bootcamp Exercises in [GitHub](https://github.com/) and we allso
use GitHub to store our own code and collaborate with each other. 
Follow the steps below to ensure that you have Git installed, sign up for GitHub and set up ssh keys
to make it easy to check code in and out.

# Git Command Line

As a minimum you need the git command line tools.
[Git Installation](https://github.com/git-guides/install-git)

# GitHub Sign up

If you don't already have an account, follow instructions here 
[GitHub signup](https://docs.github.com/en/get-started/signing-up-for-github/signing-up-for-a-new-github-account)
A free account is sufficient.

# GitHub SSH 

Follow the "Connect with SSH" instructions on the [GitHub Authentication](https://docs.github.com/en/authentication) page.

# Validate Git

Start by creating your own git repository in GitHub. 

When creating the repository, select the option to create a .gitignore file, as we are working in JavaScript and node,
select the **Node** .gitignore option - we need this because otherwise we would needlessly add a large number of node library 
files to git. As a general principle, favour early creation of the basic .gitignore files for projects.

<img width="488" alt="image" src="https://user-images.githubusercontent.com/4056027/185902293-b7de9a1c-9fd8-4700-8488-623020560325.png">

Once you have created your repository, clone it using SSH, and then open the cloned directory in VS Code. 
We suggest you then use git command line tools to verify that you understand the common git workflows.
Work through the checklist below, not that some workflows only make sense when working with another developer
so coopt another student!
VS Code offers a gitbash shell terminal, which is a convenient command line for git work.

## Checklist

Here is a checklist of common workflows:

* Create and checkout a branch.
* Use git status to verify that you are in the expected branch, and also
examine the status after each step below
* Create a JavaScript file and commit it to your local repository.
* Push to the remote repository - verify that you can see it when browsing GitHub
* Experiment with branching and merging - have a colleague make a branch from your branch
and edit the file, while you also edit the same file. Merge the branches, what happens? 
How can you resolve the situation.

# Sourcetree

Install Sourcetree and open your working directory. Observe the visual representation of
of your project history. Ensure that you can branch, commit and merge using Sourcetree.