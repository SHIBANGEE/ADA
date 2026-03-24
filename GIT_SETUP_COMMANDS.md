# Git Setup & Push Commands for ADA Project

## Prerequisites
✅ .gitignore file exists  
✅ All code changes complete  
✅ Application tested and working  

## Step 1: Configure Git (First Time Only)
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

## Step 2: Create GitHub Repository
1. Go to https://github.com/new
2. Repository name: `ada-travel-assistant` (or your preferred name)
3. Description: `AI-powered travel planning and productivity assistant`
4. Choose Public or Private
5. **DO NOT** initialize with README, .gitignore, or license
6. Click "Create repository"

## Step 3: Initialize Local Repository & Push

### Option A: If this is a NEW repository (no git folder exists)
```bash
# Initialize git repository
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit: ADA Travel Assistant with AI features

- Complete Next.js frontend with dashboard
- Express.js backend API
- Python microservices for NLP, prediction, optimization
- Travel features: flights, hotels, activities, budget tracking
- AI features: email copilot, task management, knowledge base
- Design system with two-color brand (#0F172A, #2563EB)
- Full accessibility compliance
- All form inputs optimized for visibility"

# Rename branch to main
git branch -M main

# Add remote origin (replace YOUR_USERNAME and YOUR_REPO)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git

# Push to GitHub
git push -u origin main
```

### Option B: If repository already exists locally
```bash
# Check current status
git status

# Add all changes
git add .

# Commit changes
git commit -m "Update: Latest changes to ADA application"

# Push to GitHub
git push origin main
```

## Step 4: Verify Upload
Go to https://github.com/YOUR_USERNAME/YOUR_REPO to see your code online!

## Common Git Commands Reference

### Check Status
```bash
git status                    # See changed files
git log --oneline            # View commit history
git remote -v                # Check remote URL
```

### Make Changes
```bash
git add filename.tsx         # Add specific file
git add .                    # Add all files
git commit -m "message"      # Commit with message
git push                     # Push to GitHub
```

### Branching
```bash
git branch feature-name      # Create new branch
git checkout feature-name    # Switch to branch
git checkout -b feature-name # Create and switch
git merge feature-name       # Merge branch to current
```

### Undo Changes
```bash
git restore filename.tsx     # Discard changes in file
git reset HEAD~1             # Undo last commit (keep changes)
git reset --hard HEAD~1      # Undo last commit (discard changes)
```

## Project Structure Summary
```
ADA/
├── apps/
│   ├── api/          # Express.js backend (Port 3001)
│   └── web/          # Next.js frontend (Port 3000)
├── services/         # Python microservices
│   ├── auth/
│   ├── nlp-extraction/
│   ├── prediction/
│   ├── optimization/
│   └── event-detection/
├── packages/         # Shared TypeScript packages
└── shared/          # Shared Python utilities
```

## Troubleshooting

### "Git not found"
- Install Git from https://git-scm.com/download/win
- Restart PowerShell/VSCode after installation

### "Permission denied (publickey)"
- Set up SSH keys: https://docs.github.com/en/authentication/connecting-to-github-with-ssh
- Or use HTTPS URL instead

### "Failed to push"
- Check internet connection
- Verify GitHub repository exists
- Ensure you have write access to the repository

### Large files warning
- Check if any large files are accidentally committed
- Use Git LFS for files >50MB: https://git-lfs.github.com/

## Next Steps After Push
1. ✅ Add repository description on GitHub
2. ✅ Add topics/tags (typescript, nextjs, python, ai, travel)
3. ✅ Enable GitHub Pages (if applicable)
4. ✅ Set up GitHub Actions for CI/CD
5. ✅ Add collaborators (Settings → Collaborators)
6. ✅ Create LICENSE file
7. ✅ Add shields/badges to README.md

---
**Note**: Replace `YOUR_USERNAME` and `YOUR_REPO` with your actual GitHub username and repository name.
