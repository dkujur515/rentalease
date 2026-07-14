# 📦 RentEase - Premium Full-Stack Rental Platform

RentEase is a full-stack web application designed for renting furniture and home appliances. Built with a modern tech stack, RentEase provides flexible, tenure-based pricing subscriptions, an intuitive shopping cart, secure checkout, a dedicated customer portal, and a powerful administrator dashboard.

---

## 🌟 Core Features

### 👤 Customer Experience
- **Interactive Product Catalog:** Browse furniture and appliances with real-time text search and category filters.
- **Flexible Tenure Pricing Matrix:** Choose different rental durations (1, 3, 6, or 12 months) on individual product details; pricing scales dynamically.
- **Advanced Shopping Cart:** Adjust quantities and modify tenures of items directly inside the cart. Refundable security deposits and monthly rent are calculated instantly.
- **Simulated Checkout & Payments:** Place rental bookings using mock credit/debit cards, UPI, or Net Banking options.
- **My Rentals Dashboard:** Track active, scheduled, and completed rental agreements along with due dates.

### 🛡️ Administrative Controls
- **Metrics Dashboard:** View real-time analytics including total orders, active subscriptions, cumulative revenue, and stock count.
- **Product Inventory Management (CRUD):** Add, update, and manage products, upload image URLs, configure tenure-based pricing structures, and control inventory.
- **Order Processing:** Oversee customer rental requests and process pending orders.

### 🔑 Authentication & Security
- **JWT Authorization:** Secured endpoints with token verification.
- **Role-Based Routing:** Protected page guards for customer routes (`/checkout`, `/my-rentals`) and administrator panels (`/admin`).
- **Autofill Quick-Login:** Quick-credentials buttons on the Login page for convenient testing.

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite, Tailwind CSS 3, React Router 7, Lucide Icons, Fetch API |
| **Backend** | Node.js, Express 5, Mongoose 9, JWT (JsonWebToken), BcryptJS, CORS, Dotenv |
| **Database** | MongoMemoryServer (Embedded for zero-config runs) or MongoDB Atlas |

---

## 📂 Project Structure

```
RentEase/
├── backend/
│   ├── config/          # DB connections and environment configs
│   ├── middleware/      # Auth guards and validation layers
│   ├── models/          # Mongoose schemas (User, Product, Order, Rental)
│   ├── routes/          # API endpoint router files
│   ├── server.js        # Entry server point with automatic seeding logic
│   └── test.js          # API integration tests
│
├── frontend/
│   ├── public/          # Static assets
│   ├── src/
│   │   ├── components/  # Layout components (Navbar, etc.)
│   │   ├── context/     # React state managers (AuthContext, CartContext)
│   │   ├── pages/       # Route pages (Home, Catalog, AdminDashboard, etc.)
│   │   ├── App.jsx      # Navigation routing & global providers
│   │   └── main.jsx     # Root rendering entry
```

---

## 🚀 Setup & Execution Guide

### 🍎 macOS Setup Notes (Important)
1. **AirPlay Receiver Port Conflict (Port 5000)**: macOS uses port `5000` for the Control Center's AirPlay Receiver. To avoid port conflicts, the backend has been configured to run on port **`5001`** (updated in `backend/.env`). The frontend API configuration is updated to target `http://localhost:5001/api`.
2. **Local Portable Node.js**: If you do not have Node.js installed globally (e.g. `npm command not found`), a portable Node.js environment has been set up inside the `.node` folder at the root of the project. You can run all commands by prefixing them with the local path or exporting it.

---

### Option A: Using the Local Portable Node.js (Zero Setup)

If you don't have Node.js installed on your Mac, you can use the pre-downloaded portable Node.js binary inside the `.node` directory:

1. **Open your terminal and run this command once to load the local Node path into your session**:
   ```bash
   export PATH="/Users/deepomankujur/Desktop/RentEase-main 2/.node/bin:$PATH"
   ```
2. **Verify Node is active**:
   ```bash
   node --version  # Should output v20.18.0
   npm --version   # Should output 10.8.2
   ```
3. **Run the Backend Server**:
   ```bash
   cd backend
   npm install
   npm run dev
   ```
   *The server runs on `http://localhost:5001`.*

4. **Run the Frontend App** (in a new terminal window, load the path again):
   ```bash
   export PATH="/Users/deepomankujur/Desktop/RentEase-main 2/.node/bin:$PATH"
   cd frontend
   npm install
   npm run dev
   ```
   *The application will boot on `http://localhost:5173`.*

---

### Option B: Installing Node.js Globally

If you prefer to install Node.js globally on your Mac:

1. **Install Node.js via Homebrew**:
   ```bash
   brew install node
   ```
   *Or download the macOS installer from [nodejs.org](https://nodejs.org/).*

2. **Run Backend Server**:
   ```bash
   cd backend
   npm install
   npm run dev
   ```

3. **Run Frontend App**:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

### 🛠️ Editor Configuration (VS Code)

To suppress CSS linting warnings for Tailwind directives (e.g., `@tailwind`, `@apply`, `@layer`) in VS Code, a workspace configuration is included in `.vscode/settings.json`:
```json
{
  "css.lint.unknownAtRules": "ignore"
}
```
*Tip: Installing the official **Tailwind CSS IntelliSense** extension is highly recommended for autocomplete and automatic syntax support.*

---

## 🧪 Testing

To run backend integration tests:
1. In the `backend` directory, run:
   ```bash
   npm test
   ```
   *This programmatically checks user register/login flows, product seedings, and order dispatch sequences.*

---

## 🔑 Demo Access Credentials

The database seeds default test accounts automatically on launch:

### 👤 Test Customer Account
- **Email:** `user@rentease.com`
- **Password:** `user123`

### 🛡️ Test Admin Account
- **Email:** `admin@rentease.com`
- **Password:** `admin123`

---

## 🔌 API Documentation Summary

### 🔐 Authentication (`/api/auth`)
- `POST /register` - Create new customer/admin user account.
- `POST /login` - Log in and obtain JWT token.
- `GET /me` - Retrieve profile info of currently logged-in user.

### 📦 Products (`/api/products`)
- `GET /` - Fetch all catalog products (with search query parsing).
- `GET /:id` - Retrieve details of a single product (validates ID format, returning `400` if invalid).

### 🛒 Orders & Checkout (`/api/orders`)
- `POST /` - Place a new order (adds rentals to active subscriptions).

### 📅 Rentals (`/api/rentals`)
- `GET /` - Fetch list of active rentals for the current customer.

### 🛡️ Admin Actions (`/api/admin`)
- `GET /stats` - Retrieve administrative metrics.
- `POST /products` - Insert a new product into the database.
- `PUT /products/:id` - Edit product specifications and pricing (validates ID format).
- `DELETE /products/:id` - Delete a product from inventory (validates ID format).
- `GET /orders` - Fetch all orders submitted on the platform.
# rentalease
