# Restaurant Management System

A Node.js, Express, MongoDB and EJS application for managing restaurants, food items, customers, orders and delivery partners. It includes a browser-based admin dashboard and REST API endpoints.

## Main modules
- Customers: create, view, update and delete customer records
- Restaurants: manage restaurant details
- Food menu: manage food items and availability
- Orders: manage orders and their delivery status
- Delivery partners: manage partner records
- Dashboard: overview cards and recent orders

## Technology
Node.js (ES modules), Express, MongoDB/Mongoose, EJS, express-validator and CSS/Tailwind browser CDN.

## Setup
1. Install Node.js 18 or newer and make sure MongoDB is available (local MongoDB or MongoDB Atlas).
2. Open a terminal in `REST_API_Project`.
3. Install dependencies:
   ```bash
   npm install
   ```
4. Copy `.env.example` to `.env` and set your own MongoDB connection string. Never share or commit `.env`.
5. Start the application:
   ```bash
   npm start
   ```
6. Open `http://localhost:5000/dashboard` for the admin dashboard. API routes are under `http://localhost:5000/api`.

## Important
- The supplied `.env` credentials have deliberately not been included. Use your own database connection string.
- `node_modules` is not included; run `npm install` after extracting the ZIP.
- Review and understand the controllers, models, routes and validators before presenting or modifying the project. Credit the original source/license where required and describe your own changes accurately.

## Project structure
`config/` database connection; `models/` schemas; `controllers/` request logic; `routes/` API routes; `validators/` request validation; `middleware/` error handling; `views/` EJS dashboard; `public/` browser assets.
