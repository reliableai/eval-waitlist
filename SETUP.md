# Waitlist Page Setup Guide

This guide will walk you through deploying your waitlist page to GitHub Pages and connecting it to your Namecheap domain (evalyoureval.com).

## Step 1: Get Your Web3Forms Access Key

Web3Forms is a free service that will email you the signup submissions.

1. Go to https://web3forms.com
2. Enter your email: **fabio.casati@gmail.com**
3. Click "Get Access Key"
4. Check your email and copy the access key
5. Open `index.html` in this folder
6. Find the line: `<input type="hidden" name="access_key" value="YOUR_ACCESS_KEY_HERE">`
7. Replace `YOUR_ACCESS_KEY_HERE` with your actual access key

## Step 2: Create GitHub Repository

1. Go to https://github.com and sign in (or create an account)
2. Click the "+" icon in the top right → "New repository"
3. Repository name: `eval-waitlist` (or any name you prefer)
4. Make it **Public** (required for free GitHub Pages)
5. Click "Create repository"

## Step 3: Upload Your Files to GitHub

Option A: Using Git command line (if you have Git installed):

```bash
cd /Users/fab/git/eval_waiting_list
git init
git add .
git commit -m "Initial commit - waitlist page"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/eval-waitlist.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

Option B: Using GitHub web interface:

1. On your new repository page, click "uploading an existing file"
2. Drag and drop `index.html` and `CNAME` files
3. Click "Commit changes"

## Step 4: Enable GitHub Pages

1. In your GitHub repository, click "Settings" (top menu)
2. Click "Pages" in the left sidebar
3. Under "Source", select "Deploy from a branch"
4. Under "Branch", select "main" and "/root"
5. Click "Save"
6. Wait a few minutes - your site will be live at `https://YOUR_USERNAME.github.io/eval-waitlist/`

## Step 5: Connect Your Namecheap Domain

### Part A: Add CNAME file to repository

1. Create a file named `CNAME` (no extension) in your repository
2. Add this single line to the file: `evalyoureval.com`
3. Commit the file

### Part B: Configure DNS in Namecheap

1. Log in to Namecheap at https://www.namecheap.com
2. Go to "Domain List" and click "Manage" next to evalyoureval.com
3. Click on "Advanced DNS" tab
4. Add these DNS records:

**Remove any existing A or CNAME records for @ and www first, then add:**

| Type  | Host | Value                   | TTL       |
|-------|------|-------------------------|-----------|
| A     | @    | 185.199.108.153         | Automatic |
| A     | @    | 185.199.109.153         | Automatic |
| A     | @    | 185.199.110.153         | Automatic |
| A     | @    | 185.199.111.153         | Automatic |
| CNAME | www  | YOUR_USERNAME.github.io | Automatic |

Replace `YOUR_USERNAME` with your actual GitHub username.

5. Save all changes

### Part C: Configure Custom Domain in GitHub

1. Go back to your GitHub repository → Settings → Pages
2. Under "Custom domain", enter: `evalyoureval.com`
3. Click "Save"
4. Wait a few minutes, then check the "Enforce HTTPS" checkbox (this might take up to 24 hours to become available)

## Step 6: Test Everything

1. Wait 10-30 minutes for DNS to propagate
2. Visit https://evalyoureval.com
3. Fill out the form and submit
4. Check your email (fabio.casati@gmail.com) for the notification

## Troubleshooting

- **DNS not working yet?** DNS changes can take up to 48 hours to propagate globally, but usually work within 10-30 minutes
- **Form not sending emails?** Make sure you replaced `YOUR_ACCESS_KEY_HERE` in index.html with your actual Web3Forms access key
- **GitHub Pages not deploying?** Make sure your repository is Public, not Private

## What Happens When Someone Signs Up

1. They fill out: Name, Email, Company, Job Title
2. Form submits to Web3Forms
3. You receive an email at fabio.casati@gmail.com with all their information
4. They see a success message on the page

## Need Help?

- Web3Forms documentation: https://docs.web3forms.com
- GitHub Pages documentation: https://docs.github.com/en/pages
- Namecheap DNS setup: https://www.namecheap.com/support/knowledgebase/article.aspx/319/2237/how-can-i-set-up-an-a-address-record-for-my-domain/
