# Portfolio Website

A beautiful, responsive portfolio website built with HTML, CSS, and JavaScript featuring a creative professional mix of design and development work.

## Features

✨ **Modern Design**
- Clean, professional layout
- Fully responsive (mobile, tablet, desktop)
- Smooth animations and transitions

🌓 **Dark Mode**
- Toggle between light and dark themes
- Theme preference is saved to browser storage

📁 **Portfolio Section**
- Filterable project gallery
- Categories: All, Design, Development, Creative
- Project cards with tech stack tags

📝 **Blog Section**
- Latest articles showcase
- Date stamps for each post
- Read more links

📄 **Resume Section**
- Experience timeline
- Education details
- Certifications
- Downloadable resume button

💬 **Contact Form**
- Functional form with validation
- Contact information section
- Social media links

## File Structure

```
portfolio/
├── index.html          # Main HTML file with all sections
├── css/
│   └── styles.css      # Styling and responsive design
├── js/
│   └── script.js       # Interactivity (dark mode, filtering, form)
└── assets/             # Folder for images (optional)
```

## How to Use

### 1. Open Locally
Simply open `index.html` in any modern web browser. No server required!

### 2. Customize Your Information

#### Personal Details
Edit the following in `index.html`:
- **Name/Title** in the hero section
- **About me** text and skills in the About section
- **Contact info** (email, phone, location, social links)

#### Portfolio Projects
Replace the example projects in the Portfolio section with your own:
```html
<div class="portfolio-item" data-category="design">
    <div class="portfolio-image">
        <div class="placeholder">Your Project Name</div>
    </div>
    <div class="portfolio-info">
        <h3>Your Project Title</h3>
        <p>Project description...</p>
        <div class="tech-stack">
            <span>Technology 1</span>
            <span>Technology 2</span>
        </div>
    </div>
</div>
```

#### Blog Posts
Update the blog section with your articles:
```html
<article class="blog-card">
    <div class="blog-header">
        <h3>Your Article Title</h3>
        <span class="blog-date">Date</span>
    </div>
    <p>Article preview text...</p>
    <a href="#" class="read-more">Read More →</a>
</article>
```

#### Resume/Experience
Edit the Resume section with your actual experience:
```html
<div class="resume-item">
    <h4>Your Job Title</h4>
    <p class="company">Company Name | Year - Year</p>
    <ul>
        <li>Achievement 1</li>
        <li>Achievement 2</li>
    </ul>
</div>
```

### 3. Customize Colors

Edit the CSS variables in `css/styles.css` to match your brand:

```css
:root {
    /* Light Mode Colors */
    --bg-color: #ffffff;
    --text-color: #1a1a1a;
    --accent-color: #6c5ce7;           /* Main brand color */
    --accent-hover: #5f3dc4;           /* Hover state */
    --secondary-bg: #f5f5f5;
    --border-color: #e0e0e0;
}

body.dark-mode {
    /* Dark Mode Colors */
    --bg-color: #1a1a1a;
    --text-color: #ffffff;
    --accent-color: #8e7cc3;
    --accent-hover: #a89fd1;
    --secondary-bg: #2d2d2d;
    --border-color: #444;
}
```

### 4. Add Images

To add project images:
1. Place images in the `assets/` folder
2. Replace the placeholder divs with actual img tags:

```html
<!-- Instead of: -->
<div class="portfolio-image">
    <div class="placeholder">Design Project</div>
</div>

<!-- Use: -->
<div class="portfolio-image">
    <img src="assets/project-image.jpg" alt="Project Name">
</div>
```

Then update the CSS for `.portfolio-image` to display images properly.

## Features Explanation

### Dark Mode
- Click the moon/sun icon in the navigation to toggle dark mode
- Your preference is automatically saved and restored on next visit

### Portfolio Filtering
- Click filter buttons (All, Design, Development, Creative) to filter projects
- Works based on the `data-category` attribute on portfolio items

### Contact Form
- Form validation ensures all required fields are filled
- Currently shows a success message (in production, integrate with a backend service like Formspree or EmailJS)

### Smooth Scrolling
- Navigation links smoothly scroll to sections
- Active link highlighting shows which section you're viewing

## Integration Options

### Contact Form Backend
To make the contact form functional, integrate with a service:

1. **Formspree** (Free tier available)
   - Change form action to: `https://formspree.io/f/YOUR_ID`

2. **EmailJS** (Client-side)
   - Add EmailJS SDK and configure in `script.js`

3. **Your Backend**
   - Update the form submission handler in `script.js`

### Adding a Real Blog
To link actual blog posts:
- Update "Read More" links to point to individual blog pages
- Create separate HTML files for each blog post

### Resume PDF Download
To enable PDF downloads:
1. Place your resume PDF in the assets folder
2. Update the download button link

## Browser Compatibility

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## Tips for Best Results

1. **Optimize Images** - Use tools like TinyPNG to compress images
2. **SEO** - Update the page title and meta description
3. **Analytics** - Add Google Analytics for tracking
4. **Performance** - Keep JavaScript minimal and CSS optimized
5. **Deployment** - Use services like Netlify, Vercel, or GitHub Pages for free hosting

## Deployment

### Using GitHub Pages (Free)
1. Create a GitHub repository
2. Push this folder to the repository
3. Enable GitHub Pages in repository settings
4. Your site will be live at: `https://username.github.io/repository-name`

### Using Netlify (Free)
1. Sign up at netlify.com
2. Drag and drop the portfolio folder
3. Netlify will automatically deploy your site

## Customization Checklist

- [ ] Update personal information and contact details
- [ ] Replace portfolio project examples with your work
- [ ] Update blog posts with your content
- [ ] Add your resume/experience
- [ ] Customize colors to match your brand
- [ ] Add project images
- [ ] Update skills section
- [ ] Set up contact form backend
- [ ] Deploy to hosting platform
- [ ] Add Google Analytics (optional)

## Support & Questions

For questions about specific implementations, refer to the code comments in the respective files.

## License

Feel free to use and modify this template for your personal portfolio!

---

**Last Updated:** May 2026
