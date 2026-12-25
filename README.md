# Mithran — Restaurant Ordering Website

React + Tailwind CSS + Vite website configured for **Virudhunagar, Tamil Nadu**.

## Included
- Responsive restaurant homepage and food menu
- Search, category filters, favourites and shopping cart
- Delivery checkout with customer name, phone, full address/area/landmark
- **Cash on Delivery and UPI** payment choices
- WhatsApp order summary with delivery address and selected payment method
- UPI app intent link (requires your real UPI ID)
- Admin dashboard: view orders, order value, update order status, toggle menu availability
- Browser localStorage persistence

## Run locally
Requires Node.js 18+.

```bash
npm install
npm run dev
```

Open the Vite local URL (usually http://localhost:5173).

## Required before launch
Open `src/App.jsx` and set:
- `WHATSAPP_NUMBER` to your WhatsApp number with country code, digits only.
- `UPI_ID` to the restaurant's real UPI ID, e.g. `restaurant@bank`.

The UPI option opens a UPI payment intent. This starter does **not** verify payments automatically. Check payment in your bank/UPI app before accepting or preparing an order. WhatsApp checkout requires the customer to press Send.

## Production requirements
Orders and menu settings are stored only in the current browser. The admin dashboard has no authentication. Before accepting real public orders, add a secure backend/database, admin login, server-side order validation, delivery-area rules and verified payment integration. Confirm delivery charges, minimum order and serviceable areas with the restaurant.

## Build
```bash
npm run build
npm run preview
```
