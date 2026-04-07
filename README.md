# TÚTU – Landing Page · Stay Media Assessment Submission

## Overview
A fully responsive landing page for **TÚTU** cocktail brand, faithfully built from the provided Figma design.

---

## Tech Stack

| Layer | Technology |
|---|---|
| CMS | WordPress (custom theme) |
| Styling | Custom CSS (no framework) |
| Interactivity | Vanilla JS + React components (via wp_enqueue) |
| Fonts | Playfair Display + DM Sans (Google Fonts) |
| Responsive | Mobile-first, 3 breakpoints |

---

## WordPress Implementation

### Theme Structure
```
tutu-theme/
├── style.css           ← Theme registration
├── functions.php       ← Enqueue scripts/styles
├── index.php           ← Main template
├── header.php          ← Nav + hero
├── footer.php          ← Footer + newsletter
├── front-page.php      ← Landing page template
├── template-parts/
│   ├── services.php
│   ├── testimonials.php
│   └── blog-posts.php
└── assets/
    ├── css/style.css
    ├── js/main.js
    └── js/react-components.jsx
```

### functions.php (key enqueue)
```php
function tutu_enqueue_scripts() {
    wp_enqueue_style('tutu-fonts', 'https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400;1,700&family=DM+Sans:wght@300;400;500;600&display=swap');
    wp_enqueue_style('tutu-style', get_template_directory_uri() . '/assets/css/style.css', [], '1.0.0');
    
    // React (CDN for dev, bundled for prod)
    wp_enqueue_script('react', 'https://unpkg.com/react@18/umd/react.production.min.js', [], '18', true);
    wp_enqueue_script('react-dom', 'https://unpkg.com/react-dom@18/umd/react-dom.production.min.js', ['react'], '18', true);
    wp_enqueue_script('tutu-react', get_template_directory_uri() . '/assets/js/react-components.js', ['react', 'react-dom'], '1.0.0', true);
    wp_enqueue_script('tutu-main', get_template_directory_uri() . '/assets/js/main.js', ['tutu-react'], '1.0.0', true);
    
    // Pass WP data to JS
    wp_localize_script('tutu-main', 'tutuData', [
        'ajaxUrl' => admin_url('admin-ajax.php'),
        'nonce'   => wp_create_nonce('tutu_nonce'),
        'posts'   => tutu_get_recent_posts(),
    ]);
}
add_action('wp_enqueue_scripts', 'tutu_enqueue_scripts');
```

---

## React Components

The testimonials carousel and newsletter form are implemented as React components mounted into WordPress template slots.

### TestimonialsCarousel (React)
```jsx
// assets/js/react-components.jsx
const { useState, useEffect } = React;

const TestimonialsCarousel = ({ testimonials }) => {
  const [current, setCurrent] = useState(0);

  useEffect(() => {
    const timer = setInterval(() => {
      setCurrent(c => (c + 1) % testimonials.length);
    }, 5000);
    return () => clearInterval(timer);
  }, [testimonials.length]);

  const slide = testimonials[current];
  return (
    <div className="testimonials-inner">
      <div className="testimonial-slide active">
        <p className="testimonial-title">{slide.title}</p>
        <p className="testimonial-text">{slide.text}</p>
        <div className="stars">{'★'.repeat(slide.rating)}{'☆'.repeat(5 - slide.rating)}</div>
        <p className="testimonial-author">— {slide.author}</p>
      </div>
      <div className="testimonial-controls">
        <button className="testimonial-btn" onClick={() => setCurrent(c => (c - 1 + testimonials.length) % testimonials.length)}>‹</button>
        <div className="testimonial-dots">
          {testimonials.map((_, i) => (
            <span key={i} className={`dot${i === current ? ' active' : ''}`} onClick={() => setCurrent(i)} />
          ))}
        </div>
        <button className="testimonial-btn" onClick={() => setCurrent(c => (c + 1) % testimonials.length)}>›</button>
      </div>
    </div>
  );
};

// Mount when DOM ready
document.addEventListener('DOMContentLoaded', () => {
  const el = document.getElementById('react-testimonials');
  if (el && window.tutuData?.testimonials) {
    ReactDOM.render(<TestimonialsCarousel testimonials={window.tutuData.testimonials} />, el);
  }
});
```

---

## Sections Built

- [x] **Navigation** – Fixed, transparent → frosted glass on scroll, mobile hamburger
- [x] **Hero** – Full-viewport, parallax background, animated CTA
- [x] **Marquee** – Infinite scroll brand text band
- [x] **Services** – 3-column card grid, hover zoom, featured pink-border highlight
- [x] **Customer Counter** – Animated number count-up on scroll-into-view
- [x] **Testimonials** – Auto-playing carousel with dot navigation (React component)
- [x] **Blog Posts** – 3-column card grid with hover lift effect
- [x] **Newsletter** – Inline subscribe form with success state
- [x] **Footer** – Logo, 3-column links, social links, copyright

---

## Responsiveness

| Breakpoint | Columns |
|---|---|
| Desktop (>900px) | 3-column grids |
| Tablet (600–900px) | 2-column grids |
| Mobile (<600px) | 1-column stacked |

---

## Deployment (WordPress)

1. Upload `tutu-theme/` to `/wp-content/themes/`
2. Activate theme in WP Admin → Appearance → Themes
3. Set front page: Settings → Reading → Static Page → select "Home"
4. Add testimonials via custom post type (or ACF repeater field)
5. Blog posts auto-populate from WP posts loop

---

## Standalone HTML Demo

`index.html` — fully self-contained demo (no server required), identical visual output.
Open in any browser to preview.

---

*Submitted by: [Your Name] · April 2026*
