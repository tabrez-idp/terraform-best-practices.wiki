Welcome to the terraform-best-practices wiki!

# terraform-best-practices

This repo is created to document terraform best practices to be used in production environment

1. Storing terraform working code in version control to share it with other teammates, track the history of all infrastructure and use the commit log for debugging:

# Initialize Git
git init

# Add terraform folders and files within it
git add .

# Commit to git repo
git commit -m "Initial commit"

Create .gitignore file with following contents:

.terraform
*.tfstate
*.tfstate.backup

# Add .gitignore to repo
git add .gitignore
git commit -m "Add a .gitignore file"

Create a Git repository to share with your teammates

# Configure your local Git repo to use the newly created repo as a remote endpoint named origin
git remote add origin git@github.com:<YOUR_USERNAME>/<YOUR_REPO_NAME>.git

# Share your commits with your teammates
git push origin main

# Whenever you want to see changes your teammates have made, you can pull them from origin:
git pull origin main
