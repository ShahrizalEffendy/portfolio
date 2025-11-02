# Setup Instructions

## Quick Start Guide

### 1. Add Your Profile Image

**IMPORTANT**: Add your profile photo before deploying!

- Create or use your profile photo (recommended size: 500x500px, square)
- Save it as `profile.jpg` in the root directory
- Supported formats: JPG, PNG, WebP

If you don't have a profile photo ready, you can:
- Use a placeholder from [UI Faces](https://uifaces.co/)
- Use [Unsplash](https://unsplash.com/s/photos/professional-portrait)
- Create an avatar at [Avatar Maker](https://avatarmaker.com/)

### 2. Customize Your Information

Edit `index.html` and update:

#### Personal Info:
- Line 7: Update the description meta tag
- Line 8: Your name
- Line 9: Website title
- Line 68: Your name (logo)
- Line 101: Your name in heading
- Lines 102-106: Your title/roles (typing animation)
- Lines 113-121: Social media links (GitHub, LinkedIn, Email)

#### About Section (Lines 140-200):
- Update your bio
- Change statistics (projects, years, clients)
- Modify the code snippet with your info

#### Journey Section (Lines 215-265):
- Update education and work history
- Modify dates and descriptions

#### Projects Section (Lines 275-430):
- Replace project placeholders
- Add your real projects with links

#### Skills Section (Lines 440-550):
- Update skill levels
- Add/remove skills as needed

#### Contact Section (Lines 570-630):
- Update email addresses
- Update social media handles

### 3. Test Locally

Open `index.html` in your browser to preview:
```bash
# Option 1: Double-click index.html

# Option 2: Use a local server (recommended)
# If you have Python installed:
python -m http.server 8000

# If you have Node.js installed:
npx http-server

# Then open: http://localhost:8000
```

### 4. Push to GitHub

```bash
# Initialize git (already done)
git add .
git commit -m "Initial commit: Icy starry portfolio"

# Create a new repository on GitHub.com
# Name it: portfolio (or any name you prefer)

# Add remote and push
git branch -M main
git remote add origin https://github.com/ShahrizalEffendy/portfolio.git
git push -u origin main
```

### 5. Deploy to Netlify

#### Method 1: Connect GitHub (Recommended)

1. Go to [Netlify](https://app.netlify.com/)
2. Sign up/Login (you can use your GitHub account)
3. Click "Add new site" → "Import an existing project"
4. Choose "GitHub"
5. Authorize Netlify to access your GitHub
6. Select your `portfolio` repository
7. Netlify auto-detects settings from `netlify.toml`
8. Click "Deploy site"
9. Wait 1-2 minutes for deployment
10. Your site is live! 🎉

#### Method 2: Drag & Drop

1. Go to [Netlify Drop](https://app.netlify.com/drop)
2. Drag your entire project folder
3. Your site goes live instantly!

### 6. Configure Custom Domain (Optional)

1. In Netlify dashboard, click "Domain settings"
2. Click "Add custom domain"
3. Enter your domain name
4. Follow DNS configuration instructions
5. Wait for DNS propagation (5-30 minutes)

### 7. Enable Contact Form

The contact form is ready for Netlify Forms:

1. Open `index.html`
2. Find the form (around line 590)
3. Add these attributes to the `<form>` tag:
   ```html
   <form class="contact-form" data-aos="fade-left" id="contactForm" name="contact" netlify>
   ```
4. Add a hidden input inside the form:
   ```html
   <input type="hidden" name="form-name" value="contact">
   ```
5. Commit and push changes
6. Netlify will automatically handle form submissions!

You'll receive emails when someone submits the form.

## Troubleshooting

### Profile Image Not Showing
- Ensure the file is named exactly `profile.jpg`
- Check file size (should be under 5MB)
- Try a different image format if issues persist

### Netlify Deployment Failed
- Check that all files are committed to GitHub
- Ensure `netlify.toml` is in the root directory
- Check Netlify deploy logs for specific errors

### Contact Form Not Working
- Make sure you added `netlify` attribute to the form
- Add the hidden input field
- Deploy changes to Netlify (forms don't work locally)

### GitHub Push Issues
- Verify your GitHub credentials
- Make sure the repository exists on GitHub
- Check if you have write access to the repository

## Customization Tips

### Change Color Scheme
Edit CSS variables in `styles.css` (lines 6-16)

### Add More Projects
Copy a project card and modify the content

### Modify Animations
Adjust animation speeds in `script.js`

### Add More Sections
Follow the HTML structure pattern

## Next Steps

After deployment:
1. Share your portfolio URL on social media
2. Add the URL to your GitHub profile
3. Include it in your resume/CV
4. Update content regularly with new projects
5. Monitor analytics (enable in Netlify dashboard)

## Support

Need help? Check:
- [Netlify Documentation](https://docs.netlify.com/)
- [GitHub Guides](https://guides.github.com/)
- Open an issue on your repository

---

Good luck with your portfolio! 🚀❄️
