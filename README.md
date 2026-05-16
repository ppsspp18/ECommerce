# 🛒 ECommerce — Full-Stack MERN eCommerce Platform

> **DES602 Course Project** 
> Prof. Amar Kumar Behera | Jan 2025 – Feb 2025

A feature-rich eCommerce web application built with the **MERN Stack** (MongoDB, Express.js, React.js, Node.js). The platform supports complete product browsing, user authentication, cart management, order placement, Razorpay payment gateway integration, and automated email notifications via Brevo.

---

## 📌 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Architecture Overview](#-architecture-overview)
- [API Endpoints](#-api-endpoints)
- [Environment Variables](#-environment-variables)
- [Getting Started](#-getting-started)
- [Scripts](#-scripts)
- [Third-Party Integrations](#-third-party-integrations)
- [Security](#-security)
- [Author](#-author)

---

## ✨ Features

### 🛍️ Customer-Facing
- **Product Listing & Search** — Browse paginated product catalog (12 per page, configurable), filter and search by category/keyword
- **Product Detail Pages** — View descriptions, images, pricing, stock status, and customer reviews
- **Shopping Cart** — Add/remove/update items with real-time Redux state management and instant UI updates
- **User Authentication** — Register, login, and manage profile with JWT-secured sessions
- **Checkout & Payments** — Integrated Razorpay payment gateway for secure online transactions
- **Order History** — Track past orders with full order details per user profile
- **Review System** — Authenticated users can submit product ratings and reviews stored in MongoDB

### 🛠️ Admin-Facing
- **Product Management** — Create, update, and delete product listings with image uploads (via Multer)
- **Order Management** — View all orders, update delivery status
- **User Management** — View registered users

### 📧 Notifications
- **Automated Emails** — Order confirmation and notification emails sent via Brevo (formerly Sendinblue) SMTP

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React.js, Redux (state management), React Router |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB, Mongoose ODM |
| **Authentication** | JSON Web Tokens (JWT), bcrypt |
| **Payments** | Razorpay |
| **Email** | Brevo (Nodemailer + SMTP) |
| **File Uploads** | Multer |
| **Validation** | express-validator |
| **Dev Tools** | Nodemon, Concurrently, dotenv |

---

## 📁 Project Structure

```
ECommerce/
│
├── backend/                    # Node.js / Express backend
│   ├── server.js               # Entry point — sets up Express app & DB connection
│   ├── seeder.js               # Database seeding / destruction script
│   │
│   ├── config/                 # Configuration (DB connection, etc.)
│   ├── controllers/            # Route handler logic
│   │   ├── userController.js   # Auth, profile management
│   │   ├── productController.js# Product CRUD, reviews
│   │   └── orderController.js  # Order creation, status updates
│   │
│   ├── middleware/             # Express middlewares
│   │   ├── authMiddleware.js   # JWT verification, role guards
│   │   └── errorMiddleware.js  # Global error handler
│   │
│   ├── models/                 # Mongoose schemas
│   │   ├── userModel.js        # User profiles, hashed passwords
│   │   ├── productModel.js     # Products, embedded reviews
│   │   └── orderModel.js       # Order history, payment info
│   │
│   ├── routes/                 # Express routers
│   │   ├── userRoutes.js
│   │   ├── productRoutes.js
│   │   └── orderRoutes.js
│   │
│   └── utils/                  # Utility helpers (email sender, token gen, etc.)
│
├── frontend/                   # React.js frontend (CRA)
│   ├── public/
│   └── src/
│       ├── components/         # Reusable UI components (Navbar, ProductCard, etc.)
│       ├── pages/              # Route-level page components
│       │   ├── HomePage.jsx
│       │   ├── ProductPage.jsx
│       │   ├── CartPage.jsx
│       │   ├── CheckoutPage.jsx
│       │   ├── OrderPage.jsx
│       │   ├── LoginPage.jsx
│       │   ├── RegisterPage.jsx
│       │   └── admin/          # Admin-only pages
│       │
│       ├── redux/              # Redux store, slices, async thunks
│       │   ├── store.js
│       │   ├── slices/
│       │   └── actions/
│       │
│       └── App.jsx             # Root component with routing
│
├── uploads/                    # Static folder for uploaded product images
│
├── env.example                 # Sample environment variable template
├── package.json                # Root scripts (concurrently runs both servers)
└── .gitignore
```

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT (Browser)                      │
│                React.js + Redux + React Router               │
│   Product Pages · Cart · Checkout · Auth · Order History    │
└────────────────────────┬────────────────────────────────────┘
                         │  HTTP (REST API)
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                   BACKEND (Node.js / Express)                │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  /api/users  │  │ /api/products│  │   /api/orders    │  │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │
│         │                 │                   │             │
│  ┌──────▼─────────────────▼───────────────────▼──────────┐  │
│  │          Middleware: JWT Auth · express-validator       │  │
│  └──────────────────────┬────────────────────────────────┘  │
│                         │                                   │
│  ┌────────────┐  ┌──────▼──────┐  ┌─────────────────────┐  │
│  │  Razorpay  │  │  MongoDB    │  │  Brevo SMTP Email   │  │
│  │  (Payment) │  │ (Mongoose)  │  │  (Nodemailer)       │  │
│  └────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

**Data Flow:**
1. User interacts with the React frontend → Redux dispatches an action
2. Async thunk makes a REST API call to the Express backend
3. Backend validates the JWT, processes the request via a controller
4. Controller queries/updates MongoDB via Mongoose models
5. On order placement → Razorpay processes payment; Brevo sends confirmation email
6. Response returned → Redux store updated → React re-renders with new state

---

## 🔌 API Endpoints

### Users `/api/users`
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/` | Public | Register a new user |
| POST | `/login` | Public | Login and receive JWT |
| GET | `/profile` | 🔒 User | Get logged-in user's profile |
| PUT | `/profile` | 🔒 User | Update user profile |
| GET | `/` | 🔒 Admin | List all users |
| DELETE | `/:id` | 🔒 Admin | Delete a user |

### Products `/api/products`
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/` | Public | Fetch paginated product list (with search) |
| GET | `/:id` | Public | Get single product details |
| POST | `/` | 🔒 Admin | Create a new product |
| PUT | `/:id` | 🔒 Admin | Update product details |
| DELETE | `/:id` | 🔒 Admin | Delete a product |
| POST | `/:id/reviews` | 🔒 User | Submit a product review |

### Orders `/api/orders`
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/` | 🔒 User | Place a new order |
| GET | `/myorders` | 🔒 User | Get logged-in user's orders |
| GET | `/:id` | 🔒 User | Get order by ID |
| PUT | `/:id/pay` | 🔒 User | Mark order as paid (post Razorpay) |
| GET | `/` | 🔒 Admin | List all orders |
| PUT | `/:id/deliver` | 🔒 Admin | Mark order as delivered |

---

## 🔐 Environment Variables

Copy `env.example` to `.env` in the project root and fill in your values:

```env
NODE_ENV=development
PORT=5000

# MongoDB
MONGO_URI=ADD_YOUR_MONGO_URI_HERE

# JWT
JWT_SECRET=ADD_YOUR_JWT_SECRET_HERE

# Razorpay Payment Gateway
RAZORPAY_KEY_ID=ADD_YOUR_RAZORPAY_KEY_ID
RAZORPAY_KEY_SECRET=ADD_YOUR_RAZORPAY_KEY_SECRET

# Brevo (Email Service via SMTP)
EMAIL_HOST=smtp-relay.brevo.com
EMAIL_PORT=587
EMAIL_USER=ADD_YOUR_BREVO_LOGIN
EMAIL_PASS=ADD_YOUR_BREVO_PASSWORD
EMAIL_FROM=ADD_YOUR_BREVO_LOGIN

# Pagination
PAGINATION_MAX_LIMIT=12
```

> ⚠️ **Never commit your `.env` file.** It is listed in `.gitignore`.

---

## 🚀 Getting Started

### Prerequisites
- Node.js v18+
- MongoDB (local or Atlas cloud URI)
- A [Razorpay](https://razorpay.com/) account (Test mode is fine for development)
- A [Brevo](https://www.brevo.com/) account for SMTP email credentials

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/ppsspp18/ECommerce.git
cd ECommerce

# 2. Set up environment variables
cp env.example .env
# → Edit .env with your actual credentials

# 3. Install all dependencies (root + frontend)
npm run build
```

### Seed Sample Data (Optional)

```bash
# Import sample products and users into MongoDB
npm run data:import

# To wipe the database
npm run data:destroy
```

### Run the Application

```bash
# Development mode — runs backend (nodemon) + frontend (CRA) concurrently
npm run dev
```

The frontend will be available at `http://localhost:3000`  
The backend API will be available at `http://localhost:5000`

---

## 📜 Scripts

| Script | Command | Description |
|--------|---------|-------------|
| `npm run dev` | `concurrently "npm run server" "npm run client"` | Start both servers in development |
| `npm run server` | `nodemon backend/server.js` | Start backend with auto-reload |
| `npm run client` | `npm start --prefix frontend` | Start React frontend |
| `npm start` | `node backend/server.js` | Start backend (production) |
| `npm run build` | Install deps + build React | Production build |
| `npm run data:import` | `node backend/seeder.js` | Seed the database |
| `npm run data:destroy` | `node backend/seeder.js -d` | Wipe the database |

---

## 🔗 Third-Party Integrations

### 💳 Razorpay (Payments)
- Integrated via the official `razorpay` npm package
- Order amount is sent to Razorpay on checkout to create a payment order
- After successful payment, the frontend receives a payment ID which is verified on the backend
- Order status is updated to **Paid** in MongoDB upon successful verification

### 📧 Brevo Email (via Nodemailer)
- Uses `nodemailer` with Brevo's SMTP relay (`smtp-relay.brevo.com` on port 587)
- Sends automated order confirmation emails to the user upon successful checkout
- Configurable sender address and credentials via environment variables

### 🖼️ Multer (Image Uploads)
- Handles multipart form data for product image uploads
- Uploaded images are stored in the `/uploads` directory and served as static files

---

## 🔒 Security

- **Passwords** are hashed with `bcrypt` before storage — plain-text passwords are never saved
- **Authentication** uses stateless JWT tokens stored in HTTP-only cookies (via `cookie-parser`)
- **Route Protection** — sensitive routes are guarded by `authMiddleware` which verifies JWT validity and user roles (User vs Admin)
- **Input Validation** — all incoming request bodies are validated using `express-validator` to prevent malformed data
- **CORS** — configured to restrict cross-origin requests to known origins
- **Compression** — `compression` middleware reduces response payload sizes

---

## 👤 Author

**Prakhar Pathak**  
Course: DES602 

---

## 📄 License

This project is licensed under the **MIT License**.
