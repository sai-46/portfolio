# Sai Lakshmi Solleti - Portfolio Website

A clean, professional, and fully responsive student portfolio website built with pure HTML, CSS, and minimal JavaScript.

## Features

- ✨ Modern and attractive design
- 📱 Fully responsive (mobile, tablet, desktop)
- 🎨 Beautiful gradient backgrounds
- 🌙 Smooth hover effects and animations
- 🧭 Clean navigation bar with multi-page navigation
- 📧 Contact section with social links
- ⚡ Fast loading performance
- 🚀 No external frameworks or dependencies

## Pages

1. **index.html** - Home page with hero section
2. **about.html** - About Me page with personal description
3. **skills.html** - Skills page with animated skill cards
4. **education.html** - Education page with timeline-style history
5. **projects.html** - Projects page with project showcases
6. **certifications.html** - Certifications page with certificate gallery
7. **achievements.html** - Achievements page with achievement cards
8. **contact.html** - Contact page with contact information

## How to Use

### Local Preview

1. Open `index.html` in your web browser
2. Or use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (if you have http-server installed)
   npx http-server
   ```

### Deployment

#### GitHub Pages

1. Create a new GitHub repository
2. Upload all files (`index.html`, `styles.css`, `script.js`)
3. Go to repository Settings > Pages
4. Select the main branch and save
5. Your portfolio will be live at `https://yourusername.github.io/repository-name`

#### Netlify

1. Go to [Netlify Drop](https://app.netlify.com/drop)
2. Drag and drop the portfolio folder
3. Your site will be live instantly

## Customization

### Update Personal Information

Edit `index.html` to update:

- **Name**: Change "Sai Lakshmi Solleti" in the hero section
- **Contact Info**: Update phone number, email, social links
- **Skills**: Add or remove skill cards
- **Education**: Update education timeline
- **Projects**: Add more project cards
- **Certifications**: Add certification cards
- **Achievements**: Add achievement cards

### Add Resume

1. Place your resume PDF in the project folder (name it `resume.pdf`)
2. Update the resume download link in `index.html`:
   ```html
   <a href="resume.pdf" class="btn btn-primary btn-large" download>
   ```

### Add Project Images

1. Create a `images` folder in the project directory
2. Add project screenshots
3. Update project card in `index.html`:
   ```html
   <div class="project-image">
       <img src="images/project-name.jpg" alt="Project Name">
   </div>
   ```

### Customize Colors

Edit `styles.css` and modify the CSS variables at the top:

```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    --accent-color: #f093fb;
    /* ... other variables */
}
```

### Add More Projects

Copy the project card structure in `index.html`:

```html
<div class="project-card">
    <div class="project-image">
        <i class="fas fa-image project-icon"></i>
    </div>
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p class="project-description">Project description here...</p>
        <div class="project-tech">
            <span class="tech-badge">Technology 1</span>
            <span class="tech-badge">Technology 2</span>
        </div>
        <a href="https://github.com" target="_blank" class="btn btn-project">
            <i class="fab fa-github"></i> View on GitHub
        </a>
    </div>
</div>
```

## File Structure

```
portfolio/
├── index.html          # Home page with hero section
├── about.html          # About Me page
├── skills.html         # Skills page
├── education.html     # Education page
├── projects.html       # Projects page
├── certifications.html # Certifications page
├── achievements.html   # Achievements page
├── contact.html        # Contact page
├── styles.css          # All CSS styles (shared across all pages)
├── script.js           # JavaScript for interactivity (shared across all pages)
├── README.md           # This file
└── images/             # (Optional) Folder for project images
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Performance

- Lightweight (~50KB total)
- No external dependencies
- Fast loading time
- Optimized CSS
- Minimal JavaScript

## Credits

- Icons: Font Awesome (CDN)
- Fonts: System fonts (Segoe UI, Tahoma, Geneva, Verdana)

## License

This portfolio template is free to use and modify for personal projects.

---

**Built with ❤️ using HTML, CSS, and JavaScript**
