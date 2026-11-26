# e-plantShopping

**Paradise Nursery** is an online plant shop built with React and Redux Toolkit. The repository name is `e-plantShopping`.

## Overview

- **Landing page** with a background image, the company name (Paradise Nursery), an About Us paragraph and a **Get Started** button that opens the product page.
- **Product listing page** with plants grouped into categories (Air Purifying, Aromatic Fragrant, Insect Repellent, Medicinal, Low Maintenance). Each card shows a thumbnail, name, description and price, plus an **Add to Cart** button that becomes disabled ("Added to Cart") after use.
- **Navbar** on the product and cart pages with Home, Plants and Cart links, and a cart icon that shows the total number of items.
- **Shopping cart page** with thumbnail, name, unit price, subtotal, increase / decrease buttons, a delete button, total plants, total cost, **Continue Shopping** and **Checkout** ("coming soon" message) buttons.

## Tech stack

- React 18 + Vite
- Redux Toolkit (`CartSlice.jsx` with `addItem`, `removeItem`, `updateQuantity`)

## Run locally

```bash
npm install
npm run dev
```

## Live demo

https://pupuu05.github.io/e-plantShopping/
