# Developer Portfolio

A clean, modern, and responsive personal portfolio website built with HTML, CSS, and JavaScript.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Smooth Animations**: Scroll-based animations and interactive hover effects
- **Modern UI**: Clean, professional design with gradient hero section
- **Interactive Navigation**: Mobile-friendly hamburger menu
- **Project Showcase**: Grid layout for displaying your projects
- **Contact Form**: Built-in contact form for visitors to reach you
- **Social Links**: Easy integration with GitHub, LinkedIn, and email

## Setup Instructions

1. **Customize Your Information**
   - Open [index.html](index.html) and replace placeholder content:
     - "Your Name" with your actual name
     - Update the hero section subtitle and description
     - Modify the About section with your story
     - Update the tech list with your technologies

2. **Add Your Projects**
   - Replace project titles, descriptions, and tags in the Projects section
   - Add project URLs to the "View Project" links
   - Update technology tags for each project

3. **Add Images**
   - Add your profile picture as `assets/profile.jpg`
   - Add project screenshots as `assets/project1.jpg`, `assets/project2.jpg`, `assets/project3.jpg`
   - Recommended image sizes:
     - Profile: 400x400px (square)
     - Projects: 600x400px (landscape)

4. **Update Social Links**
   - Replace placeholder URLs in the Contact section:
     - GitHub: `https://github.com/yourusername`
     - LinkedIn: `https://linkedin.com/in/yourusername`
     - Email: `your.email@example.com`

5. **Customize Colors** (Optional)
   - Open [styles.css](styles.css)
   - Modify CSS variables in the `:root` section to change colors:
     ```css
     :root {
         --primary-color: #6366f1;
         --secondary-color: #8b5cf6;
         /* ... other variables */
     }
     ```

## File Structure

```
portolio/
├── index.html          # Main HTML file
├── styles.css          # All styling
├── script.js           # Interactive functionality
├── assets/             # Images and media
│   └── .gitkeep        # Placeholder for git
└── README.md           # This file
```

## Running the Portfolio

Simply open [index.html](index.html) in your web browser. No build process or server required!

For development, you can use:
- **VS Code Live Server**: Right-click on index.html and select "Open with Live Server"
- **Python Simple Server**: Run `python -m http.server 8000` in the project directory
- **Any local web server** of your choice

## Customization Tips

### Changing the Gradient
The hero section uses a purple gradient. To change it, modify this in [styles.css](styles.css:189):
```css
.hero {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

### Adding More Sections
Follow the same pattern as existing sections in [index.html](index.html):
```html
<section id="new-section" class="new-section">
    <div class="container">
        <h2 class="section-title">Section Title</h2>
        <!-- Your content -->
    </div>
</section>
```

### Form Integration
The contact form currently shows an alert. To integrate with a backend:
1. Replace the form submission handler in [script.js](script.js:42)
2. Consider using services like:
   - Formspree
   - EmailJS
   - Netlify Forms
   - Custom backend API

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Next Steps

1. Replace all placeholder content with your information
2. Add your actual images to the assets folder
3. Update social links
4. Test on different devices
5. Deploy to:
   - GitHub Pages
   - Netlify
   - Vercel
   - Any static hosting service

## License

Feel free to use this template for your personal portfolio!

## Questions or Issues?

If you need help customizing your portfolio, check the code comments in each file for guidance.
