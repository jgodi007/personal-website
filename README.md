# IT Professional Portfolio Website

A modern, responsive portfolio website for IT professionals showcasing services, portfolio, and skills.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Clean and professional design with gradient elements
- **Multiple Pages**: Home, About, Portfolio, and Contact pages
- **Contact Form**: Functional contact form with validation
- **Services Showcase**: Display your IT services and expertise
- **Portfolio Section**: Showcase your projects with technologies used
- **Navigation**: Sticky navigation bar for easy access

## Folder Structure

```
IT-Professional-Website/
├── index.html                 # Home page
├── package.json              # Project configuration
├── README.md                 # This file
├── assets/
│   ├── css/
│   │   └── style.css        # Main stylesheet
│   ├── js/
│   │   └── script.js        # JavaScript functionality
│   └── images/              # Image assets
└── pages/
    ├── about.html           # About page
    ├── portfolio.html       # Portfolio page
    └── contact.html         # Contact page
```

## Getting Started

### Prerequisites

- A modern web browser
- (Optional) Node.js for running a local development server

### Installation

1. Navigate to the project folder:
```bash
cd IT-Professional-Website
```

2. (Optional) Install dependencies for local development server:
```bash
npm install
```

### Running the Website

#### Option 1: Direct File Access
Simply open `index.html` in your web browser.

#### Option 2: Using Local Server (Recommended)
```bash
npm start
```
This will start a local server at `http://localhost:8000`

## Customization

### Basic Information
Update the following with your information:

1. **Navigation Brand** - Change "IT Professional" in all HTML files
2. **Contact Information** - Update email, phone, and location in `pages/contact.html`
3. **Professional Details** - Modify bio and certifications in `pages/about.html`
4. **Portfolio Projects** - Add your projects in `pages/portfolio.html`
5. **Services** - Update service offerings in `index.html`

### Colors & Styling

Edit `assets/css/style.css` to customize:
- Color scheme (Primary color: `#667eea`, Secondary: `#764ba2`)
- Fonts and typography
- Spacing and layout
- Responsive breakpoints

### Images

Add images to the `assets/images/` folder and reference them in HTML:
- Replace placeholder divs with actual images
- Update image paths in HTML files

## Pages Overview

### index.html (Home)
- Hero section with call-to-action
- Services overview
- Featured section with CTA button
- Links to other pages

### pages/about.html
- Professional background
- Core competencies
- Certifications
- Experience timeline

### pages/portfolio.html
- Project showcase in grid layout
- Project descriptions
- Technologies/skills used
- Project categories

### pages/contact.html
- Contact form with validation
- Contact information
- Office hours
- Social media links

## JavaScript Features

- **Navigation Highlight**: Active page indicator in navigation
- **Form Validation**: Contact form validation and error handling
- **Notifications**: Toast notifications for form feedback
- **Smooth Scrolling**: Smooth anchor link navigation

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Responsive Breakpoints

- Desktop: 1200px and above
- Tablet: 768px to 1199px
- Mobile: Below 768px

## SEO Optimization

- Meta descriptions on all pages
- Semantic HTML structure
- Responsive viewport settings
- Alt text ready for images

## Future Enhancements

- [ ] Add blog section
- [ ] Implement dark mode toggle
- [ ] Add testimonials/reviews section
- [ ] Integrate email backend for contact form
- [ ] Add download resume button
- [ ] Analytics integration
- [ ] Social media feed integration

## Deployment

### Static Hosting Options
- GitHub Pages
- Netlify
- Vercel
- AWS S3
- Azure Static Web Apps

### Basic GitHub Pages Deployment
1. Create a GitHub repository
2. Push your code to main branch
3. Enable GitHub Pages in repository settings
4. Your site will be available at `https://yourusername.github.io/repository-name`

## Performance Tips

- Optimize images before adding to `assets/images/`
- Minify CSS and JavaScript for production
- Consider lazy loading for images
- Use a CDN for static assets

## Security

- Form data is validated on the client-side
- For production, implement backend validation and CSRF protection
- Never hardcode sensitive information
- Use environment variables for configuration

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues or questions:
1. Check the code comments
2. Review the HTML structure
3. Verify CSS file is linked correctly
4. Check browser console for JavaScript errors

## Version History

### v1.0.0 (2025)
- Initial release
- 4 main pages (Home, About, Portfolio, Contact)
- Responsive design
- Contact form with validation
- Modern styling with gradients

---

**Last Updated**: 2025-11-27

Happy coding! Feel free to customize this website to match your unique professional brand.
