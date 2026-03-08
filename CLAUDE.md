# Website Project: Beautiful Creative Portfolio

## 1. Project Overview
Build a single-page, responsive website that showcases creative work (design, photography, art, etc.). The site should feel modern, elegant, and visually striking. It must load quickly and work smoothly on all devices (mobile, tablet, desktop).

## 2. Design Philosophy
- **Minimal but bold** – clean layouts with purposeful white space.
- **Use of subtle animations** (fade-ins, hover effects) to enhance user experience.
- **High-quality imagery** – background images and project thumbnails.
- **Accessible** – good contrast, semantic HTML, and keyboard navigation.

## 3. Color Palette
- Primary: Deep navy `#0B1E33`
- Accent: Gold `#C9A96B`
- Background: Off-white `#F8F6F4`
- Text: Dark gray `#2D2D2D`
- Additional: Soft blush `#F3E9E0` for cards/sections

## 4. Typography
- Headings: "Playfair Display", serif (Google Fonts)
- Body: "Inter", sans-serif (Google Fonts)
- Font sizes: fluid scaling using `clamp()` for responsiveness.

## 5. Layout & Sections
The page should consist of:

### a. Hero Section
- Full-screen height with a background image (placeholder: use a subtle abstract or nature image).
- Centered headline: "Creating visual stories that inspire."
- Subheadline: "Design • Photography • Art"
- A prominent call-to-action button: "View Portfolio" (scrolls to the portfolio section).
- Smooth scrolling for all anchor links.

### b. About Section
- Two-column layout (text left, image right).
- Left column: A short bio, skills (list), and a "Contact" button.
- Right column: A circular portrait placeholder.

### c. Portfolio / Work Section
- Grid of project cards (3–6 cards, responsive: 1 column on mobile, 2–3 on desktop).
- Each card: an image, project title, and category (e.g., "Branding").
- On hover, image scales slightly and overlay shows a "View Project" link.

### d. Testimonials Section
- Carousel/slider of client testimonials (3 slides).
- Each slide: quote, client name, role, and optional avatar.
- Manual navigation dots and autoplay (optional).

### e. Contact Section
- Simple contact form: name, email, message, and submit button.
- Form should be styled consistently and show validation messages.
- Also display email address and social media icons (links to placeholder profiles).

### f. Footer
- Copyright notice and a back-to-top button.

## 6. Features & Interactions
- **Sticky navigation bar** that appears after scrolling past hero (background becomes semi-transparent).
- **Mobile menu** – hamburger icon that opens a full-screen overlay menu with navigation links.
- **Smooth scroll** for internal links.
- **Lazy loading** for images to improve performance.
- **Light animation on scroll** – sections fade in when they enter the viewport (use Intersection Observer or CSS).

## 7. Technology Stack
- **HTML5** with semantic elements.
- **CSS3** (no frameworks – pure CSS with CSS variables for theming).
- **JavaScript** (vanilla, no external libraries unless necessary for the carousel).
- All code should be well-commented and organized in separate files: `index.html`, `styles.css`, `script.js`.

## 8. Content Placeholders
- Use placeholder images from Unsplash or placeholder text (Lorem Ipsum) where needed.
- Ensure images have appropriate `alt` attributes.

## 9. Deliverables
- A complete, self-contained folder with the three files above.
- The website should be fully functional and ready to deploy.

## 10. Notes for Claude
- Prioritize clean, maintainable code.
- Ensure the design is unique and not a generic template.
- Add subtle micro-interactions to delight users (e.g., button hover effects, form input focus glow).