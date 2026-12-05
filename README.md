# Amader Khamar — polished frontend prototype

A responsive, Bangla-first marketplace prototype for farmers, buyers, transport partners and admins.

## Run locally

1. Install **Node.js 20.19+** or Node.js 22 LTS.
2. Extract this ZIP and open the `amader-khamar` folder in VS Code.
3. Open the VS Code terminal in this folder.
4. Run:

   ```bash
   npm install
   npm run dev
   ```

5. Open the local address printed by Vite (usually `http://localhost:5173`).

To verify the production build:

```bash
npm run build
```

## What is included

- Responsive desktop and mobile layouts; Bangla-first interface with English toggle.
- Role switcher for Buyer, Farmer, Transporter and Admin demos.
- Marketplace with crop search, category filters, sorting, product details and saved items.
- Farmer listing form with local image preview.
- Demo order creation, order history and wallet screens.
- Transport job board, messaging preview, admin dashboard and KYC review queue.
- Browser voice search where the browser supports Web Speech Recognition.
- Demo listings and orders saved in browser LocalStorage.

## Important: prototype, not production

This is a frontend-only demo. It does **not** connect to a server or database. Login/OTP, NID/KYC verification, real-time chat/video, GPS tracking, transporter matching, payment gateway, escrow, payouts, dispute resolution, insurance and admin actions are not live. The role switcher is for demonstration only. Demo orders do not reserve real stock or move money. LocalStorage is not secure storage.

Product photos load from Unsplash and Google Fonts load from Google Fonts, so those visuals need an internet connection. Replace sample images and demo data before launch.

## Recommended next stage

Connect a secure backend and database, then implement authentication and role permissions, verified user onboarding, real listings/orders, server-side inventory, chat, transport dispatch, payment/escrow integrations and admin audit logs. Perform accessibility, device, security and field testing with actual farmers before public use.

## Phase 1 visual + interaction update

This update adds a brighter agricultural colour palette, softer cards and shadows, responsive touch-friendly category chips, hover/press feedback, smooth page motion and reduced-motion support. Saved crops now persist in LocalStorage and can be filtered from the marketplace. Farmer listing creation now includes a crop category and validates positive price/quantity. Order creation checks the requested quantity against the available demo stock. The message preview supports a local-only demo conversation.

These improvements are still frontend-only. Saved crops, listings, orders and demo messages are stored in the current browser only; they are not shared with other users or synced to a server.
