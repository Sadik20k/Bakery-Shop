# Bakery-Shop
Sunset-themed bakery storefront and admin inventory console powered by Firebase Firestore with client-side HTML5 Canvas image compression, real-time catalog updates, stock toggling, price editing, and product publishing.
# Benu Bakery — Storefront & Admin Console

A dark sunset-themed bakery web application and live inventory management system built with HTML, CSS, Vanilla JavaScript (ES Modules), and **Firebase Firestore**[cite: 1, 3, 4, 5]. Products added or updated from the admin panel are stored in Firestore and displayed on the storefront[cite: 1, 3, 4, 5].

## Key Features

- **Storefront & Live Menu (`index.html`, `products.html`):** Displays featured specials and the full bakery catalog with product images, prices in BDT (`৳`), descriptions, and `In Stock` / `Sold Out` badges[cite: 4, 5].
- **Admin Console (`admin.html`):**
  - **Access Gate:** Protected by a client-side security code check[cite: 1].
  - **Client-Side Image Optimization:** Resizes high-resolution images (up to `1000px` max dimension) and compresses them to `0.82` quality JPEG Base64 using HTML5 `<canvas>` before saving[cite: 1].
  - **Inventory Management:** Add new products, toggle stock status, update prices, and delete items directly in Firestore[cite: 1].
- **Contact & Counter Info (`contact.html`):** Shows bakery counter contact details and outlet location in Natore, Rajshahi[cite: 2].

## Project Structure

- `index.html` — Landing page and latest specials showcase[cite: 4]
- `products.html` — Full product catalog fetched from Firestore[cite: 5]
- `admin.html` — Product publisher and live inventory manager[cite: 1]
- `contact.html` — Store contact and location page[cite: 2]
- `firebase-config.js` — Firebase project configuration[cite: 3]

## Setup & Usage

1. Clone or download the repository files into a project folder.
2. Update `firebase-config.js` with your own Firebase project credentials and configure Firestore security rules for the `benuBakeryData` collection[cite: 1, 3].
3. Serve the folder using a local development server (such as VS Code Live Server) so ES module imports work properly.
4. Open `admin.html` to publish and manage products, and view them on `index.html` or `products.html`[cite: 1, 4, 5].

> **Security Note:** This project uses client-side authentication and stores compressed image strings directly in Firestore documents. Before deploying publicly, configure proper Firebase Authentication / Firestore rules and rotate any exposed API keys if needed[cite: 1, 3].
