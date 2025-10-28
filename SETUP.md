# Repository Setup Instructions

This guide explains how to initialize and publish the GitHub repository safely without exposing your private plugin source code.

## Before You Start

**Important:** This repository showcases documentation and demonstrations only. The actual plugin source code should NOT be pushed to GitHub.

## Directory Structure

Your local working directory should look like this:

```
wc-gateways-pk/                    # Private plugin source (DO NOT PUSH)
├── wc-gateways-pk.php
├── readme.txt
├── includes/
├── assets/
├── tools/
├── release/
└── github-repo/                   # PUBLIC repository (SAFE TO PUSH)
    ├── README.md
    ├── LICENSE
    ├── CHANGELOG.md
    ├── .gitignore
    ├── SETUP.md
    ├── docs/
    │   ├── technical-overview.md
    │   ├── integration-guide.md
    │   └── security-practices.md
    └── demo/
        └── README.md
```

Only the contents of `github-repo/` should be published to GitHub.

## Step 1: Create GitHub Repository

### Via GitHub Web Interface

1. Go to https://github.com/new
2. Repository name: `wc-gateways-pakistan`
3. Description: "Professional JazzCash and Easypaisa payment gateways for WooCommerce"
4. Visibility: **Public**
5. Do NOT initialize with README (we have one)
6. Do NOT add .gitignore (we have one)
7. Do NOT add license (we have one)
8. Click "Create repository"

### Repository Settings

After creation, configure:

1. **Topics**: Add relevant tags
   - `woocommerce`
   - `payment-gateway`
   - `jazzcash`
   - `easypaisa`
   - `pakistan`
   - `wordpress-plugin`

2. **About**: Add description
   - "Professional payment gateway integration for JazzCash and Easypaisa on WooCommerce stores"
   - Website: Your sales/demo page URL (if applicable)

## Step 2: Prepare Local Repository

Open terminal and navigate to the `github-repo` folder:

```bash
cd "/Users/hamidchaudhary/Local Sites/online-store/app/public/wp-content/plugins/wc-gateways-pk/github-repo"
```

Initialize git repository:

```bash
git init
```

Add all files:

```bash
git add .
```

Check what's being added (safety check):

```bash
git status
```

You should see only these files:
- README.md
- LICENSE
- CHANGELOG.md
- .gitignore
- SETUP.md
- docs/technical-overview.md
- docs/integration-guide.md
- docs/security-practices.md
- demo/README.md

**Critical:** Make sure you DON'T see:
- Any .php files
- Any .zip files
- Any files with credentials
- The parent `wc-gateways-pk/` folder

If you see unwanted files, they're not properly gitignored. Review `.gitignore` before proceeding.

## Step 3: Initial Commit

Create your first commit:

```bash
git commit -m "Initial commit: Documentation and showcase files"
```

## Step 4: Connect to GitHub

Add your GitHub repository as remote (replace username and repo name):

```bash
git remote add origin https://github.com/muhammad-hamid-jamil/wc-gateways-pakistan.git
```

Verify remote:

```bash
git remote -v
```

## Step 5: Push to GitHub

Push your documentation:

```bash
git branch -M main
git push -u origin main
```

You'll be prompted for GitHub credentials or to use SSH keys.

## Step 6: Add Screenshots

1. Take screenshots following `demo/README.md` guidelines
2. Save them in the `demo/` folder with correct filenames
3. Add and commit:

```bash
git add demo/*.png
git commit -m "Add demo screenshots"
git push
```

## Step 7: Verify on GitHub

Visit your repository on GitHub and verify:

1. **Files visible:**
   - README.md displays correctly
   - Documentation renders properly
   - Screenshots display (after adding them)

2. **Files NOT visible:**
   - No .php source code
   - No credentials or secrets
   - No build artifacts

3. **README renders:**
   - Formatting looks good
   - Links work
   - Images display (after adding)

## Step 8: Create Releases (Optional)

### If Selling via GitHub

You can use GitHub Releases to distribute the plugin ZIP:

1. Go to repository → Releases → Create a new release
2. Tag: `v1.0.0`
3. Title: `Version 1.0.0 - Initial Release`
4. Description: Copy from CHANGELOG.md
5. Attach `wc-gateways-pk-v1.0.0.zip` as binary
6. Mark as "Latest release"
7. Publish

**Note:** Uploaded ZIPs are publicly downloadable. Only do this if you want free distribution or have separate licensing mechanism.

### If Keeping Plugin Private

Don't use GitHub Releases. Instead:
- Link to your sales page
- Provide download after purchase
- Use separate private distribution method

## Ongoing Maintenance

### Adding Screenshots

```bash
cd github-repo
git add demo/demo-checkout.png
git commit -m "Add checkout screenshot"
git push
```

### Updating Documentation

```bash
cd github-repo
# Edit docs/integration-guide.md
git add docs/integration-guide.md
git commit -m "Update integration guide with new provider information"
git push
```

### Version Updates

When releasing new plugin versions:

1. Update CHANGELOG.md with new version
2. Update README.md if features changed
3. Commit and push:

```bash
git add CHANGELOG.md README.md
git commit -m "Update for version 1.1.0"
git push
```

4. Create GitHub release tag (optional)

## Security Checklist

Before every push, verify:

- [ ] No .php files in commit (except if intentionally documented)
- [ ] No credentials or API keys
- [ ] No database dumps
- [ ] No customer data
- [ ] No server paths or IP addresses
- [ ] .gitignore is properly configured
- [ ] Only documentation and demo files

Run this check:

```bash
git diff --cached --name-only
```

Review each file before pushing.

## Troubleshooting

### Accidentally Committed Secret

If you committed a secret file:

**DO NOT** just delete and recommit. Git history keeps it.

Instead:
1. Remove from history using `git filter-branch` or BFG Repo-Cleaner
2. Force push: `git push -f origin main`
3. Immediately rotate the exposed credential

**Better:** Prevent with proper .gitignore from the start.

### Wrong Files Pushed

If wrong directory was pushed:

1. Delete repository on GitHub
2. Create new repository
3. Re-initialize locally in correct folder
4. Push again

### Large Files

GitHub has 100MB file size limit. If screenshots are too large:

1. Compress using ImageOptim or similar
2. Reduce resolution if necessary
3. Use JPG instead of PNG for photos

## Best Practices

1. **Never work in the repository root**
   - Always `cd github-repo` before git operations
   - This prevents accidentally adding parent folder

2. **Review before pushing**
   - Use `git diff` to review changes
   - Use `git status` to check staged files
   - Never use `git add .` in parent directory

3. **Separate concerns**
   - Private plugin code stays in `wc-gateways-pk/`
   - Public documentation stays in `github-repo/`
   - Never mix them

4. **Use branches for major changes**
   - Create feature branch for big documentation updates
   - Review before merging to main
   - Keeps main branch stable

5. **Write good commit messages**
   - Describe what changed and why
   - Use present tense: "Add screenshot" not "Added screenshot"
   - Reference issues if applicable

## Repository Promotion

Once published:

1. Add repository link to plugin header
2. Link from your website
3. Share on social media
4. Submit to WordPress plugin showcase sites
5. Create blog post about the plugin
6. Engage with community feedback

## Getting Help

If you need assistance:
- Check GitHub's documentation: https://docs.github.com
- Review .gitignore patterns: https://git-scm.com/docs/gitignore
- Ask on WordPress developer forums

## Final Note

This setup ensures your valuable plugin source code remains private while showcasing your work professionally. The documentation demonstrates your expertise without compromising your intellectual property.

Happy publishing!

