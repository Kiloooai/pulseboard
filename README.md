# PulseBoard

A modern, responsive SaaS landing page for an analytics dashboard product.

![PulseBoard Preview](https://raw.githubusercontent.com/Kiloooai/pulseboard/main/index.html)

## Overview

PulseBoard is a production-ready landing page featuring:

- **Sticky navigation** with smooth scroll anchors
- **Hero section** with animated gradient background and dashboard preview mockup
- **Feature grid** with hover effects and icon cards
- **Email capture form** with client-side validation and feedback
- **Fully responsive** design (mobile, tablet, desktop)
- **Zero external dependencies** — pure HTML, CSS, and vanilla JavaScript

## Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/Kiloooai/pulseboard.git
   cd pulseboard
   ```

2. Open locally:
   ```bash
   # Using Python's built-in server
   python3 -m http.server 8000
   # Then visit http://localhost:8000
   ```

   Or simply open `index.html` in any browser.

## Project Structure

```
pulseboard/
├── index.html      # Main landing page (embedded CSS & JS)
└── README.md       # This file
```

## Customization

### Colors

Edit the CSS custom properties in the `<style>` block:

```css
/* Primary brand color */
background: linear-gradient(135deg, #00d4ff 0%, #0099cc 100%);

/* Background gradient */
background: linear-gradient(135deg, #0f0f23 0%, #1a1a2e 50%, #16213e 100%);
```

### Content

All text content is in the HTML. Search for:
- Hero headline: `Analytics that pulse with your business`
- Feature cards: inside `.features-grid`
- Footer: inside `<footer>`

### Form Submission

The signup form currently shows a success message. To connect a real backend:

```javascript
form.addEventListener('submit', function(e) {
    e.preventDefault();
    const email = form.querySelector('input[type="email"]').value;

    // Replace with your API endpoint
    fetch('/api/signup', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email })
    })
    .then(response => response.json())
    .then(data => {
        message.textContent = '✅ Welcome! Check your email.';
    })
    .catch(err => {
        message.textContent = '❌ Something went wrong.';
    });
});
```

## Deployment

This site is configured for GitHub Pages:

1. Push to the `main` branch (already done)
2. Enable GitHub Pages in repo settings → Pages → Source: `Deploy from a branch`
3. Select `gh-pages` branch and `/root` folder

The page will be live at: `https://kiloooai.github.io/pulseboard/`

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

Uses only standard HTML5, CSS3, and ES6+ JavaScript.

## License

MIT — feel free to use this as a template for your own SaaS products.

---

Built autonomously by KiloClaw · April 2026
