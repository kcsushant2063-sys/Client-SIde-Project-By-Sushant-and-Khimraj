# Yomari – Client-Side Development Coursework

A multi-page, accessible website for a fictional Nepali café in London, with a validated booking form and order cart.

## About Yomari

Yomari is a neighbourhood café inspired by the food and hospitality of Nepal. The name comes from the traditional Newari sweet dumpling that is shared during festivals. The café brings together specialty coffee, Himalayan-style chai, and everyday Nepali dishes such as momo, dal bhat tarkari, sel roti and sekuwa.

The project is set in London (E1W 1UN) and aims to feel warm, welcoming and rooted in Nepali culture while remaining practical for a modern café website.

## Pages

- `index.html` – Home page with hero, highlights, opening hours, customer reviews and newsletter signup
- `menu.html` – Filterable and searchable menu with dietary options, favourites, product details and order cart
- `booking.html` – Table booking form with live validation, guest stepper and saved bookings
- `about.html` – Story of the café, values, timeline, FAQ and contact details

## Technical requirements covered

| Requirement | Where |
|---|---|
| Semantic HTML | Landmarks (`header`, `nav`, `main`, `section`, `article`, `address`, `footer`), tables with captions, form labels |
| CSS Flexbox / Grid, transitions | `css/styles.css` – layout grids, hero animation, hover effects, scroll reveal |
| JavaScript & jQuery | `js/*.js`, jQuery 3 bundled in `js/jquery.min.js` |
| Dynamic event handling | Delegated events for menu cards, cart, filters, search, theme toggle |
| Form validation | `js/booking.js` – field rules, ARIA error messages, focus management |
| Client-side storage | localStorage (theme, favourites, cart, bookings), sessionStorage (form draft) |

## Accessibility

Skip link, visible focus styles, ARIA live regions, `aria-pressed` / `aria-expanded` states, colour tokens with dark mode support, `prefers-reduced-motion`, and a responsive layout.

## How to run

Open `index.html` in any modern browser. No build step or internet connection is required for the core site.

## Individual roles

> Fill in before submitting.
- Member 1 – (e.g. HTML structure, home & about pages)
- Member 2 – (e.g. CSS, responsive design, animations)
- Member 3 – (e.g. booking form and validation)
- Member 4 – (e.g. menu page, storage, testing)

## Git repository

> Add your shared repository link here: https://github.com/your-group/your-repo

## References

- jQuery 3 – https://jquery.com (MIT licence)
- MDN Web Docs – HTML, CSS, Web Storage API and form validation guides
- WCAG 2.1 guidelines – https://www.w3.org/TR/WCAG21/
