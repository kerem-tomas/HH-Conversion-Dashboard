# GitHub Pages Publish Bundle

This folder is ready for GitHub Pages.

Files:
- index.html (your report)
- .nojekyll

## Publish without Git CLI (web only)
1. Create a new GitHub repository (public if you want anyone to open it).
2. Open the repository in GitHub web UI.
3. Upload both files from this folder: index.html and .nojekyll.
4. Go to Settings > Pages.
5. Under "Build and deployment", set:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: /(root)
6. Save and wait 1-2 minutes.
7. Your link will be:
   https://<your-github-username>.github.io/<repo-name>/

## Optional privacy-safe version
If data is sensitive, keep repo private and use GitHub Enterprise Pages only if your org supports authenticated access.
