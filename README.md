# Portfolio Website - Icy Starry Theme

A beautiful, modern portfolio website with an icy starry theme featuring animated stars, floating ice crystals, and smooth interactions.

## Features

- **Icy Starry Theme**: Beautiful blue and white color palette with animated starry background
- **Fully Responsive**: Works perfectly on all devices (desktop, tablet, mobile)
- **Smooth Animations**: Scroll animations, typing effects, and interactive elements
- **Project Showcase**: Filterable project gallery with hover effects
- **Skills Section**: Animated skill bars showing your expertise
- **Contact Form**: Functional contact form (ready for backend integration)
- **SEO Optimized**: Proper meta tags and semantic HTML
- **Fast Loading**: Optimized assets and clean code

## Sections

1. **Hero** - Eye-catching introduction with profile image and animated text
2. **About** - Personal introduction with statistics and code snippet
3. **Journey** - Timeline showing your professional journey
4. **Projects** - Showcase of your work with filtering options
5. **Skills** - Visual representation of your technical skills
6. **Contact** - Contact form and social media links

## Technologies Used

- HTML5
- CSS3 (with CSS Variables, Flexbox, Grid)
- Vanilla JavaScript (ES6+)
- Font Awesome 6.5.1
- Google Fonts (Orbitron & Poppins)

## Quick Start

### Local Development

1. Clone this repository
2. Add your profile image as `profile.jpg` in the root directory
3. Update personal information in `index.html`
4. Open `index.html` in your browser

### Deploy to Netlify

#### Option 1: Deploy from GitHub (Recommended)

1. **Push to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Icy starry portfolio"
   git branch -M main
   git remote add origin https://github.com/ShahrizalEffendy/portfolio.git
   git push -u origin main
   ```

2. **Connect to Netlify:**
   - Go to [Netlify](https://app.netlify.com/)
   - Click "Add new site" → "Import an existing project"
   - Choose "GitHub" and authorize Netlify
   - Select your portfolio repository
   - Netlify will auto-detect settings from `netlify.toml`
   - Click "Deploy site"

3. **Custom Domain (Optional):**
   - In Netlify dashboard, go to "Domain settings"
   - Click "Add custom domain"
   - Follow instructions to configure DNS

#### Option 2: Deploy via Netlify CLI

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Initialize and deploy
netlify init
netlify deploy --prod
```

#### Option 3: Drag & Drop Deploy

1. Go to [Netlify Drop](https://app.netlify.com/drop)
2. Drag your project folder
3. Your site will be live instantly!

## Customization Guide

### Update Personal Information

1. **Profile Image:**
   - Replace `profile.jpg` with your own photo (recommended size: 500x500px)

2. **Contact Information:**
   - Update email addresses in `index.html`
   - Update LinkedIn URL (search for `linkedin.com/in/shahrizaleffendy`)
   - Update GitHub URL (already set to `https://github.com/ShahrizalEffendy`)

3. **About Section:**
   - Edit the bio text in the About section
   - Update statistics (Projects, Years, Clients)
   - Modify the code snippet with your own information

4. **Journey/Timeline:**
   - Update timeline items with your education and work experience
   - Add or remove timeline entries as needed

5. **Projects:**
   - Replace placeholder images with your project screenshots
   - Update project titles, descriptions, and tags
   - Add links to live demos and GitHub repositories

6. **Skills:**
   - Update skill names and progress percentages
   - Add or remove skill categories as needed

### Color Customization

Edit CSS variables in `styles.css`:

```css
:root {
    --ice-blue: #00d4ff;        /* Primary accent color */
    --ice-light: #b3f0ff;       /* Light accent */
    --ice-dark: #004d66;        /* Dark accent */
    --ice-glow: #64ffda;        /* Glow color */
    --frost-white: #f0f9ff;     /* Text color */
    --deep-space: #0a0e27;      /* Background */
    --midnight-blue: #1a1f3a;   /* Secondary background */
}
```

### Add More Sections

You can easily add more sections by following the existing pattern:

```html
<section id="new-section" class="section">
    <div class="container">
        <h2 class="section-title" data-aos="fade-up">
            <i class="fas fa-icon"></i> Section Title
        </h2>
        <!-- Your content here -->
    </div>
</section>
```

## Contact Form Setup

The contact form currently shows a success notification. To make it functional:

### Option 1: Netlify Forms (Recommended)

1. Add `netlify` attribute to the form in `index.html`:
   ```html
   <form class="contact-form" data-aos="fade-left" id="contactForm" netlify>
   ```

2. Add a hidden input:
   ```html
   <input type="hidden" name="form-name" value="contact">
   ```

3. Deploy to Netlify - forms will automatically work!

### Option 2: Third-party Services

- [Formspree](https://formspree.io/)
- [EmailJS](https://www.emailjs.com/)
- [Web3Forms](https://web3forms.com/)

### Option 3: Custom Backend

Integrate with your own backend API by modifying the `initContactForm()` function in `script.js`.

## Performance Optimization

- Images are lazy-loaded
- CSS and JS are minified in production
- Caching headers configured in `netlify.toml`
- No external dependencies for core functionality

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # All styles
├── script.js           # JavaScript functionality
├── netlify.toml        # Netlify configuration
├── README.md           # This file
├── profile.jpg         # Your profile photo
└── .gitignore         # Git ignore file
```

## Credits

- **Icons**: [Font Awesome](https://fontawesome.com/)
- **Fonts**: [Google Fonts](https://fonts.google.com/)
- **Design**: Custom icy starry theme
- **Inspiration**: Modern portfolio designs

## License

This project is free to use for personal and commercial purposes. Attribution is appreciated but not required.

## Support

If you need help or have questions:
- Open an issue on GitHub
- Contact via email

---

Made with ❄️ by Shahrizal Effendy
