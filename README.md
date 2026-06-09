# Elysian Interiors - Interior Design Firm Website

A stunning, fully responsive website for a luxury interior design firm built with Tailwind CSS. This design combines elegant aesthetics with SEO best practices and a WordPress-inspired content structure.

## ✨ Features

- **Modern, Responsive Design** - Flawless display on all devices (mobile, tablet, desktop)
- **SEO Optimized** - Semantic HTML, meta tags, canonical URLs, descriptive alt attributes, and structured content
- **WordPress-like Content Sections** - Portfolio grid, services, testimonials, blog teasers, and contact forms
- **Smooth Animations** - Subtle hover effects, smooth scrolling, and interactive elements
- **Mobile-First Navigation** - Hamburger menu with smooth off-canvas transition
- **Accessibility Ready** - Focus states, ARIA labels, keyboard navigation support
- **High Performance** - Optimized images using external CDN, Tailwind CSS CDN, minimal custom CSS

## 🚀 Live Preview

Open `index.html` directly in any modern browser - no build steps required!

## 📁 Project Structure

```
interior-design-firm/
├── index.html          # Complete website (single file)
└── README.md           # Project documentation
```

## 🎨 Color Palette

| Color | Usage |
|-------|-------|
| Amber-600 (`#d97706`) | Primary buttons, accents |
| Gray-800 / Gray-900 | Text & footer backgrounds |
| White / Gray-50 | Backgrounds |
| Gray-500 / Gray-600 | Secondary text |

## 🖼️ Image Credits

All images are sourced from **Pexels** (free stock photography):
- Hero background: Modern living room with natural light
- Portfolio images: Various interior design projects
- About section: Design team working on blueprints
- Blog section: Design trends and inspiration

> **Note**: Replace image URLs with your own assets for production use.

## 📱 Responsive Breakpoints

- Mobile: `< 768px` (full-width, stacked layout)
- Tablet: `768px - 1024px`
- Desktop: `> 1024px` (grid layouts, multi-column)

## 🔧 Customization Guide

### Update Branding
1. **Logo**: Replace "ELYSIAN" text in header and footer
2. **Colors**: Modify Tailwind color classes (e.g., `amber-600` → `emerald-600`)
3. **Fonts**: Change Google Fonts link in `<head>`

### Images Replacement
Locate all `src="https://images.pexels.com/..."` URLs and replace with your own image paths.

### Contact Information
Update in footer and contact section:
- Studio address
- Phone number
- Email address
- Social media links

### Form Handling
The contact form currently has `action="#"` - integrate with your preferred backend:
- Formspree
- Netlify Forms
- PHP mail script
- WordPress REST API

## 🔍 SEO Features Implemented

- ✅ Semantic HTML5 structure (`<header>`, `<main>`, `<section>`, `<footer>`)
- ✅ Meta description & keywords
- ✅ Canonical URL reference
- ✅ H1-H2 hierarchy (single H1 per page)
- ✅ Descriptive alt attributes for all images
- ✅ Schema-friendly content organization
- ✅ Mobile-friendly (Google's Core Web Vitals ready)
- ✅ Fast loading (lightweight, no heavy frameworks)

## 📦 Dependencies (CDN)

- **Tailwind CSS** - Utility-first CSS framework
- **Font Awesome 6** - Icons
- **Google Fonts** - Inter & Cormorant Garamond typography

No npm, build tools, or installations required!

## 🌟 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Opera (latest)

## 📝 Content Structure

| Section | Purpose |
|---------|---------|
| Hero | Main value proposition + CTA |
| Stats | Social proof (projects, awards) |
| Portfolio | Visual showcase of work |
| Services | Core offerings |
| About Studio | Brand story + team credibility |
| Testimonials | Client reviews |
| Contact | Lead generation form |
| Blog | SEO-rich content snippets |
| Footer | Navigation + newsletter + legal |

## 🎯 Performance Tips

For production deployment:
1. Download and self-host Tailwind CSS (purge unused styles)
2. Optimize images (use WebP format, lazy loading)
3. Minify HTML/CSS/JS
4. Add proper form validation
5. Implement Google Analytics or similar

## 📄 License

This template is free for personal and commercial use.  
Image assets require attribution to Pexels (already credited via source URLs).

## 🤝 Contributing

Feel free to submit issues or enhancement requests!

## 📧 Support

For questions or custom development inquiries, reach out via the contact form in the demo or email directly (placeholder updated in code).

---

**Made with ✨ by Tailwind CSS & inspired by WordPress design patterns.**