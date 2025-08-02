# Mohamed Iqhlas A - Portfolio Website

A modern, responsive portfolio website showcasing skills in AI & Robotics Engineering. This is a static version optimized for GitHub Pages deployment.

## 🚀 Quick Deploy to GitHub Pages

### Step 1: Upload to GitHub
1. Create a new repository on GitHub (name it something like `portfolio` or `your-username.github.io`)
2. Upload all files from this `static_site` folder to your repository
3. Make sure `index.html` is in the root directory

### Step 2: Enable GitHub Pages
1. Go to your repository Settings
2. Scroll down to "Pages" section
3. Under "Source", select "Deploy from a branch"
4. Choose "main" branch and "/ (root)" folder
5. Click "Save"

### Step 3: Access Your Site
Your website will be available at:
- `https://yourusername.github.io/repository-name` (for regular repos)
- `https://yourusername.github.io` (if repo is named `yourusername.github.io`)

## 📧 Enable Contact Form

The contact form is currently set up to work with Formspree (free service):

1. Go to [Formspree.io](https://formspree.io/) and create a free account
2. Create a new form and copy your form ID
3. In `index.html`, find this line:
   ```html
   <form id="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
4. Replace `YOUR_FORM_ID` with your actual Formspree form ID
5. Commit and push the changes

## 📁 File Structure

```
static_site/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # All styling
├── js/
│   └── script.js       # JavaScript functionality
├── images/
│   ├── profile.jpg     # Profile photo
│   └── resume.pdf      # Resume file
└── README.md           # This file
```

## ✨ Features

- **Fully Responsive Design**: Optimized for all devices (mobile, tablet, desktop)
- **Mobile-First Approach**: Touch-friendly interactions and proper sizing
- **Dark/Light Theme**: Toggle between themes with mobile-optimized controls
- **Smooth Scrolling**: Elegant navigation between sections
- **Animated Skills**: Progress bars animate when scrolled into view
- **Project Showcase**: Featured projects with responsive cards
- **Contact Form**: Working contact form (with Formspree setup)
- **Resume Download**: Direct download of PDF resume
- **SEO Optimized**: Proper meta tags and structure
- **Accessibility**: Keyboard navigation and screen reader support
- **Cross-Platform**: Works on iOS, Android, and all modern browsers

## 📱 Mobile Responsiveness Features

- **Breakpoints**: 1200px, 992px, 768px, 576px, 480px, 360px
- **Touch Optimization**: 44px minimum touch targets
- **iOS Safe Areas**: Proper handling of notches and home indicators
- **Landscape Mode**: Optimized layout for mobile landscape orientation
- **No Zoom Issues**: 16px font sizes to prevent iOS zoom
- **Fast Loading**: Optimized images and efficient CSS
- **Smooth Animations**: GPU-accelerated transforms
- **Mobile Navigation**: Collapsible menu with improved UX

## 🛠️ Customization

### Update Personal Information
- Edit `index.html` to update:
  - Name and title in the hero section
  - About section content
  - Skills and percentages
  - Project descriptions
  - Contact information

### Replace Images
- Replace `images/profile.jpg` with your photo
- Replace `images/resume.pdf` with your resume
- Update project images by changing the image URLs in `index.html`

### Modify Styling
- Edit `css/style.css` to change:
  - Colors (update CSS variables at the top)
  - Fonts
  - Layout spacing
  - Animations

### Add Functionality
- Edit `js/script.js` to add:
  - Custom animations
  - Additional form validation
  - New interactive features

## 🎨 Color Scheme

The website uses these primary colors:
- Primary Blue: `#007bff`
- Success Green: `#28a745`
- Warning Orange: `#ffc107`
- Dark: `#343a40`
- Light: `#f8f9fa`

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 📄 License

This project is free to use for personal portfolios. Feel free to customize and deploy!

## 🤝 Support

If you need help with deployment or customization, feel free to reach out!

---

**Built with ❤️ using HTML5, CSS3, Bootstrap 5, and JavaScript**