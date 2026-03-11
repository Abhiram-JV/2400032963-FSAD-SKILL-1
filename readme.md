SECTION-2-FSAD
# Git Version Control Demo

## Objective
To understand the basic concepts of Git version control including repository creation, commits, and version tracking.

# 1. Check Git version
git --version

# 2. Configure username
git config --global user.name "Your Name"

# 3. Configure email
git config --global user.email "your_email@example.com"

# 4. Initialize a Git repository
git init

# 5. Check repository status
git status

# 6. Add files to staging area
git add .

# 7. Commit changes
git commit -m "Initial commit"

# 8. Connect to remote GitHub repository
git remote add origin https://github.com/username/repository-name.git

# 9. Push code to GitHub
git push -u origin main

# 10. Pull latest changes from GitHub
git pull origin main
