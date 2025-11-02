# 🚀 Deployment Guide - Step by Step

Follow these steps to deploy your icy starry portfolio to Netlify via GitHub.

## Prerequisites

- [x] Portfolio files created
- [ ] GitHub account ([Sign up here](https://github.com/join))
- [ ] Netlify account ([Sign up here](https://app.netlify.com/signup))
- [ ] Profile photo ready

---

## Step 1: Add Your Profile Photo

### Option A: Use Your Own Photo
1. Prepare your photo (500x500px recommended, square format)
2. Save it as `profile.jpg` in the portfolio folder
3. ✅ Done!

### Option B: Create a Placeholder
1. Open `create-placeholder.html` in your browser
2. Enter your initials
3. Click "Download as profile.jpg"
4. Save it in the portfolio folder
5. ⚠️ Remember to replace this later with a real photo!

---

## Step 2: Customize Your Portfolio

Open `index.html` and update:

### Quick Checklist:
- [ ] Your name (multiple places)
- [ ] Email address (update all occurrences)
- [ ] LinkedIn URL (search for `linkedin.com/in/shahrizaleffendy`)
- [ ] Bio and about section
- [ ] Education and work history (Journey section)
- [ ] Projects with your real work
- [ ] Skills and percentages
- [ ] Typing animation text (your roles)

**Tip**: Use Ctrl+F (or Cmd+F) to find and replace text quickly!

---

## Step 3: Test Locally

Open `index.html` in your browser to preview:

1. Double-click `index.html`
2. Check all sections
3. Test navigation
4. Verify all links work
5. Make sure profile image shows

---

## Step 4: Create GitHub Repository

### A. On GitHub.com:

1. Go to [GitHub](https://github.com)
2. Click the **+** icon (top right)
3. Select **"New repository"**
4. Fill in:
   - **Repository name**: `portfolio` (or your preferred name)
   - **Description**: "My personal portfolio website with icy starry theme"
   - **Visibility**: Public ✅
   - **DO NOT** initialize with README (we already have files)
5. Click **"Create repository"**
6. Keep this page open - you'll need the URL!

### B. In Your Terminal/Command Prompt:

```bash
# Navigate to your portfolio folder
cd c:\laragon\www\portfolio

# Check git status
git status

# Add all files
git add .

# Create your first commit
git commit -m "Initial commit: Icy starry portfolio website"

# Rename branch to main (if needed)
git branch -M main

# Add your GitHub repository as remote
# REPLACE 'ShahrizalEffendy' with YOUR GitHub username!
git remote add origin https://github.com/ShahrizalEffendy/portfolio.git

# Push to GitHub
git push -u origin main
```

**Note**: You might be asked for GitHub credentials. Use your:
- Username: Your GitHub username
- Password: Use a [Personal Access Token](https://github.com/settings/tokens) instead of password

### If you get authentication errors:

1. Go to [GitHub Settings → Developer settings → Personal access tokens](https://github.com/settings/tokens)
2. Click "Generate new token (classic)"
3. Give it a name: "Portfolio Deployment"
4. Select scopes: `repo` (full control)
5. Click "Generate token"
6. Copy the token (you won't see it again!)
7. Use this token as your password when pushing

---

## Step 5: Deploy to Netlify

### Method 1: GitHub Integration (Recommended) 🌟

1. **Login to Netlify**:
   - Go to [Netlify](https://app.netlify.com/)
   - Click "Sign up" or "Log in"
   - **Choose "Sign up with GitHub"** (easiest!)

2. **Import Your Project**:
   - On Netlify dashboard, click **"Add new site"**
   - Choose **"Import an existing project"**
   - Click **"Deploy with GitHub"**
   - Authorize Netlify (if asked)

3. **Select Repository**:
   - Find and click your `portfolio` repository
   - Netlify auto-detects settings from `netlify.toml`
   - Settings should show:
     - Build command: `echo 'No build required - static site'`
     - Publish directory: `.`
   - Click **"Deploy site"**

4. **Wait for Deployment**:
   - Watch the deploy logs (usually takes 30-60 seconds)
   - You'll see: "Site is live" 🎉

5. **Get Your URL**:
   - Netlify assigns a random URL like: `random-name-123.netlify.app`
   - Click on it to view your live site!

### Method 2: Manual Deploy (Alternative)

1. Go to [Netlify Drop](https://app.netlify.com/drop)
2. Drag your entire `portfolio` folder onto the page
3. Wait for upload and deployment
4. Your site goes live instantly!

**Note**: With manual deploy, you'll need to drag-drop again for updates.

---

## Step 6: Customize Your Domain (Optional)

### Change Netlify Subdomain:

1. On your site dashboard, click **"Site settings"**
2. Click **"Change site name"**
3. Enter a custom name: `shahrizal-portfolio` (or your choice)
4. Your URL becomes: `shahrizal-portfolio.netlify.app`
5. ✅ Much better!

### Use Your Own Domain (Optional):

If you own a domain (like `shahrizal.com`):

1. In Netlify dashboard, click **"Domain settings"**
2. Click **"Add custom domain"**
3. Enter your domain
4. Follow DNS instructions
5. Wait 5-30 minutes for DNS propagation
6. ✅ Your site is now on your domain!

---

## Step 7: Enable Contact Form

Make the contact form fully functional:

1. **Edit index.html**:
   Find the form (around line 590) and update:

   ```html
   <form class="contact-form" data-aos="fade-left" id="contactForm" name="contact" netlify>
       <input type="hidden" name="form-name" value="contact">
       <!-- rest of form fields -->
   </form>
   ```

2. **Commit and Push**:
   ```bash
   git add index.html
   git commit -m "Enable Netlify forms"
   git push
   ```

3. **Automatic Deployment**:
   - Netlify detects the change
   - Automatically redeploys (1-2 minutes)
   - Form is now live!

4. **Configure Notifications**:
   - In Netlify: **Settings → Forms → Form notifications**
   - Add your email to receive submissions
   - ✅ You'll get emails when people contact you!

---

## Step 8: Share Your Portfolio

Your portfolio is live! Share it:

- ✅ Add to your GitHub profile README
- ✅ Add to LinkedIn profile
- ✅ Include in your resume/CV
- ✅ Share on social media
- ✅ Add to email signature

### Update GitHub Profile:

1. Go to your GitHub profile
2. Click "Edit profile"
3. Add your portfolio URL in the "Website" field
4. Save changes

---

## Updating Your Portfolio

Whenever you make changes:

```bash
# Make your changes to files
# Then commit and push:

git add .
git commit -m "Description of changes"
git push

# Netlify automatically redeploys!
```

**That's it!** Netlify watches your GitHub repo and redeploys automatically on every push. 🎉

---

## Troubleshooting

### Problem: Git push fails

**Solution**:
- Make sure repository exists on GitHub
- Check you're using correct username
- Use Personal Access Token instead of password
- Run: `git remote -v` to verify remote URL

### Problem: Profile image doesn't show

**Solution**:
- Check filename is exactly `profile.jpg` (lowercase)
- Make sure it's in the root folder
- Try clearing browser cache (Ctrl+Shift+R)

### Problem: Netlify build fails

**Solution**:
- Check Netlify deploy logs for errors
- Verify `netlify.toml` is in root folder
- Make sure all files are committed to GitHub
- Try manual deploy to isolate issue

### Problem: Contact form doesn't work

**Solution**:
- Forms only work on Netlify (not locally)
- Verify you added `netlify` attribute to form
- Check you added hidden input with `name="form-name"`
- Make sure changes are pushed and deployed

### Problem: Site loads slowly

**Solution**:
- Optimize images (compress them)
- Check image file sizes (should be < 1MB)
- Use modern formats like WebP
- Enable Netlify's asset optimization in settings

---

## Performance Tips

Once deployed:

1. **Enable Asset Optimization**:
   - Netlify Settings → Build & deploy → Post processing
   - Enable "Bundle CSS" and "Minify JS"

2. **Add Analytics**:
   - Netlify Settings → Analytics
   - Enable to track visitors

3. **Set up Monitoring**:
   - Netlify automatically monitors uptime
   - Check dashboard for deployment history

---

## Next Steps

- [ ] Deploy to Netlify ✅
- [ ] Customize domain
- [ ] Enable contact form
- [ ] Add real projects
- [ ] Replace placeholder image
- [ ] Share on social media
- [ ] Add Google Analytics (optional)
- [ ] Set up custom email (optional)

---

## Useful Links

- 🌐 [Your GitHub Repo](https://github.com/ShahrizalEffendy/portfolio)
- 🚀 [Netlify Dashboard](https://app.netlify.com/)
- 📚 [Netlify Docs](https://docs.netlify.com/)
- 🐙 [GitHub Guides](https://guides.github.com/)

---

## Need Help?

- Check [SETUP.md](./SETUP.md) for detailed customization guide
- Read [README.md](./README.md) for feature overview
- Open an issue on your GitHub repository
- Contact Netlify support (they're very helpful!)

---

**Congratulations! Your portfolio is now live! 🎉❄️**

Made with ❄️ by Shahrizal Effendy
