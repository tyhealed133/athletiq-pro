# AthletiQ Pro Website

A simple, professional website for AthletiQ Pro - Smart Athletic Wear.

## File Structure

Your website should have the following structure:

```
athletiq-pro/
│
├── index.html
├── styles.css
├── script.js
└── README.md
```

## Where to Put the Files

1. Create a new folder on your computer called `athletiq-pro`
2. Put all three files in this folder:
   - `index.html` (main page)
   - `styles.css` (styling)
   - `script.js` (interactive features)

## How to Upload to GitHub

### Step 1: Create a GitHub Account
1. Go to https://github.com
2. Sign up for a free account if you don't have one

### Step 2: Create a New Repository
1. Click the "+" icon in the top right corner
2. Select "New repository"
3. Name it `athletiq-pro` (or any name you want)
4. Make it **Public**
5. Click "Create repository"

### Step 3: Upload Files
There are two ways to upload:

#### Option A: Upload via Website (Easiest)
1. On your new repository page, click "uploading an existing file"
2. Drag and drop all your files (`index.html`, `styles.css`, `script.js`)
3. Add a commit message like "Initial website upload"
4. Click "Commit changes"

#### Option B: Using Git (Command Line)
1. Open Terminal/Command Prompt
2. Navigate to your project folder:
   ```
   cd path/to/athletiq-pro
   ```
3. Run these commands:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/athletiq-pro.git
   git push -u origin main
   ```
   (Replace YOUR-USERNAME with your GitHub username)

### Step 4: Enable GitHub Pages (Make it Live!)
1. Go to your repository on GitHub
2. Click "Settings" tab
3. Scroll down to "Pages" in the left sidebar
4. Under "Source", select "main" branch
5. Click "Save"
6. Wait a few minutes, then your site will be live at:
   `https://YOUR-USERNAME.github.io/athletiq-pro/`

## Making Changes

After uploading, if you want to make changes:

1. Edit the files on your computer
2. Go to your GitHub repository
3. Click on the file you want to update
4. Click the pencil icon (Edit)
5. Paste your new code
6. Click "Commit changes"

OR upload the new version of the file through the upload option.

## What Each File Does

- **index.html**: The main structure of your website (content)
- **styles.css**: All the colors, fonts, and layout styling
- **script.js**: Interactive features like smooth scrolling and form handling

## Customization Tips

- To change colors: Edit the color codes in `styles.css` (like #667eea)
- To add more content: Edit `index.html`
- To change text: Edit the text between HTML tags in `index.html`

## Need Help?

If you get stuck, check out:
- GitHub's guide: https://docs.github.com/en/pages
- HTML/CSS tutorials: https://www.w3schools.com

Good luck with your website!
