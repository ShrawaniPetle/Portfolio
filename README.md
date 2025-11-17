# Portfolio Website

A modern, responsive portfolio website for Computer Science Engineering students. Built with HTML, CSS, and JavaScript.

## Features

- 🎨 Modern and clean design
- 📱 Fully responsive (mobile, tablet, desktop)
- ✨ Smooth animations and transitions
- 🚀 Fast loading and optimized
- ♿ Accessible and SEO-friendly
- 🎯 Easy to customize

## Sections

1. **Hero Section** - Introduction with call-to-action buttons
2. **About** - Personal information and statistics
3. **Skills** - Technical skills organized by category
4. **Projects** - Showcase of your projects with links
5. **Education** - Academic background timeline
6. **Contact** - Contact form and information

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A text editor (VS Code, Sublime Text, etc.)

### Installation

1. Clone or download this repository
2. Open `index.html` in your web browser
3. That's it! No build process required.

### Local Development

For a better development experience, you can use a local server:

**Using Python:**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

**Using Node.js:**
```bash
npx http-server
```

Then open `http://localhost:8000` in your browser.

## Customization

### Personal Information

1. **Hero Section** (`index.html`):
   - Update "Your Name" in the hero title
   - Modify the subtitle and description

2. **About Section**:
   - Edit the about text paragraphs
   - Update statistics (projects, experience, contributions)

3. **Contact Section**:
   - Replace email, phone, and location with your details
   - Update social media links in the hero section

### Skills

Edit the skills in `index.html` under the Skills section. Add or remove skill tags as needed.

### Projects

Update the project cards with your actual projects:
- Change project titles and descriptions
- Update technology tags
- Add your GitHub and live demo links

### Education

Modify the education timeline with your academic details:
- University/school names
- Degree information
- Dates and achievements

### Styling

Customize colors in `styles.css` by modifying the CSS variables:

```css
:root {
    --primary-color: #6366f1;
    --primary-dark: #4f46e5;
    --secondary-color: #8b5cf6;
    /* ... more variables */
}
```

### Social Media Links

Update the social media links in the hero section:

```html
<a href="YOUR_GITHUB_URL" class="social-link">
<a href="YOUR_LINKEDIN_URL" class="social-link">
<a href="mailto:YOUR_EMAIL" class="social-link">
<a href="YOUR_TWITTER_URL" class="social-link">
```

## File Structure

```
portfolio/
│
├── index.html      # Main HTML file
├── styles.css      # All styling
├── script.js       # JavaScript functionality
└── README.md       # This file
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Deployment

### GitHub Pages

1. Push your code to a GitHub repository
2. Go to Settings > Pages
3. Select your branch and save
4. Your site will be live at `https://yourusername.github.io/repository-name`

### Netlify

1. Drag and drop your project folder to [Netlify](https://www.netlify.com/)
2. Your site will be deployed instantly

### Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in your project directory
3. Follow the prompts

## Tips

- Replace placeholder images with your actual project screenshots
- Add your resume/CV download link
- Include links to your coding profiles (LeetCode, HackerRank, etc.)
- Keep the content updated with your latest projects
- Test on multiple devices before deploying

## License

This project is open source and available for personal use.

## Credits

- Icons: [Font Awesome](https://fontawesome.com/)
- Fonts: System fonts for fast loading

---

**Note:** Remember to update all placeholder content with your actual information before deploying!

