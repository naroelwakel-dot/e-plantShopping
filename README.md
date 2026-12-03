# e-plantShopping

## Paradise Nursery Shopping Application

**e-plantShopping** is the final project for the IBM course **Developing Front-End Apps with React** on Coursera. It is a React + Redux e-commerce web application for **Paradise Nursery**, an online houseplant shop.

Live demo: https://naroelwakel-dot.github.io/e-plantShopping/

## Features

- **Landing page** with a background image, a welcome message about Paradise Nursery, and a **Get Started** button that opens the product listing page.
- **Product listing page** with 30 houseplants organized into 5 categories: Air Purifying Plants, Aromatic Fragrant Plants, Insect Repellent Plants, Medicinal Plants, and Low Maintenance Plants. Each plant card shows a thumbnail image, name, description, and price, with an **Add to Cart** button.
- **Shopping cart** (Redux Toolkit): add plants to the cart, see the total number of plants in the cart icon in the navigation bar, and open the cart page.
- **Cart page** showing the total cart amount and total cost, with a thumbnail, name, unit price, and total cost for each plant, plus buttons to increase or decrease the quantity, a Delete button, **Continue Shopping**, and **Checkout** (shows "Functionality to be added for future reference").
- **Navigation bar** on the product listing and cart pages with links to Home, Plants, and Cart.
- The **Add to Cart** button becomes disabled and changes to **Added to Cart** after a plant is added.

## Technologies Used

- React (Vite)
- Redux Toolkit and React Redux for global state management
- JavaScript (JSX) and CSS

## Project Structure

- `src/App.jsx` - main application component and landing page
- `src/AboutUs.jsx` - about section of the landing page
- `src/ProductList.jsx` - product listing page, categories, and cart navigation
- `src/CartItem.jsx` - shopping cart page
- `src/CartSlice.jsx` - Redux slice with `addItem`, `removeItem`, and `updateQuantity` reducers
- `src/store.js` - Redux store configuration
- `src/main.jsx` - application entry point with the Redux `Provider`
- `src/App.css`, `src/ProductList.css`, `src/CartItem.css`, `src/AboutUs.css` - styles

## Getting Started

```bash
git clone https://github.com/naroelwakel-dot/e-plantShopping.git
cd e-plantShopping
npm install
npm run dev
```

Build for production:

```bash
npm run build
```

Deploy to GitHub Pages:

```bash
npm run deploy
```

## Repository

https://github.com/naroelwakel-dot/e-plantShopping
