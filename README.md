# Arrival E-commerce Web App

Arrival is a responsive, front-end e-commerce storefront for curated everyday products. It includes product discovery, category filtering, search, sorting, shopping bag management, account sign-in, and an order checkout flow.

**Live demo:** https://temporary-spry-zircon-2rdw823.vercel.app/

## Features

- Responsive storefront with a modern, mobile-friendly layout
- Product search and category filters
- Price sorting and an empty-results state
- Shopping bag with item quantities and total calculation
- Wishlist interactions
- Sign-in and sign-out flow
- Card, UPI, and cash-on-delivery checkout options
- Order and cart data persisted in the browser
- Promotional offer code copy action
- Keyboard shortcut: press `Cmd/Ctrl + K` to focus product search

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- IndexedDB for browser-side persistence
- LocalStorage fallback for limited browser environments
- Unsplash for product and lifestyle images
- Google Fonts

## Project Structure

```text
.
├── index.html      # Main storefront
├── login.html      # Account sign-in page
├── app.js          # Product catalog, bag, filters, and checkout UI
├── login.js        # Sign-in form behavior
├── database.js     # IndexedDB and LocalStorage data access
└── style.css       # Shared responsive styles
```

## Getting Started

No build step or package installation is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/aviralkumarverma80-droid/E-commerce-App-Web.git
   cd E-commerce-App-Web
   ```
2. Serve the project with any local static server:

   ```bash
   python3 -m http.server 8000
   ```
3. Open `http://localhost:8000` in your browser.

You can also open `index.html` directly, but a local server is recommended for consistent browser behavior.

## Data and Authentication

Arrival uses browser storage rather than an external API:

- User credentials are stored locally; passwords are hashed with SHA-256 before storage.
- The current session, cart, and orders are saved in IndexedDB.
- LocalStorage is used as a fallback when IndexedDB is unavailable.

This project is a front-end demonstration. It does not provide secure server-side authentication or process real payments. Do not enter real passwords or payment card details.

## Browser Support

The app works in modern browsers that support IndexedDB, the Web Crypto API, and standard ES6 JavaScript features.
