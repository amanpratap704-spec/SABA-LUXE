# SABA LUXE — Working Model (MVP Demo)

## Run it
1. Download and extract `SABA_LUXE_working_model.zip`.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.
3. Internet is needed for the remote editorial/product photos. The interactive demo itself runs locally.

No Node.js, database or API key is needed for this demo.

## What works
- Responsive fashion storefront and category filters.
- Product browsing with sample catalog.
- Add-to-bag, quantity changes and remove item.
- Demo checkout and order confirmation.
- Customer account view with order history.
- Demo admin panel: add/delete products and view demo orders.
- Virtual Studio: upload a local photo and preview it beside a selected product.
- Products, cart and orders persist in browser localStorage.

## Important limitations
This is a clickable front-end MVP, not a live ecommerce deployment.
- Checkout is simulated. No money is collected and no shipment is created.
- Virtual Studio is a visual preview only; it does not generate a photorealistic AI try-on or a 3D avatar.
- The admin panel is intentionally open for demonstration. Do not use it with real customer or business data.
- Data is stored only in the browser on the device where you use the demo. Clearing browser data removes it.
- Sample products and image URLs are placeholders. Replace with SABA LUXE's real catalog and licensed product photography.

## Next production steps
Connect secure customer/admin authentication, PostgreSQL, private image storage, AI try-on inference, Razorpay, shipping, tax/invoice workflows, transactional email/SMS, logging, backups, and security testing before public launch.
