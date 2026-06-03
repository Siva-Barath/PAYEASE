# PAYEASE - Mobile Recharge Web Application

A full-stack mobile recharge web application built with React, Node.js, Express, and MongoDB. Users can browse recharge plans, make payments, and manage their recharge history. Admins can manage plans, users, and transactions via a dedicated dashboard.

---

## Live Demo

- **Frontend**: https://payease-frontend.onrender.com
- **Backend API**: https://payease-backend-fmmh.onrender.com
- **Health Check**: https://payease-backend-fmmh.onrender.com/health

---

## Tech Stack

### Frontend
- React 19
- Vite
- Tailwind CSS
- React Router DOM v7
- Axios
- Lucide React (icons)
- Context API (global state)

### Backend
- Node.js
- Express.js
- MongoDB + Mongoose
- JWT Authentication
- bcryptjs (password hashing)
- express-validator
- CORS

### Deployment
- Frontend: Render (Static Site)
- Backend: Render (Web Service)
- Database: MongoDB Atlas

---

## Project Structure

```
PAYEASE/
├── src/                          # Frontend source
│   ├── assets/                   # Images (operator logos, backgrounds)
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   ├── Sidebar.jsx
│   │   ├── Header.jsx
│   │   ├── TopNav.jsx
│   │   ├── PlanCard.jsx
│   │   ├── ServiceCard.jsx
│   │   ├── LoadingSpinner.jsx
│   │   ├── ProtectedRoute.jsx
│   │   └── AdminProtectedRoute.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Login.jsx
│   │   ├── Signup.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Plans.jsx
│   │   ├── PaymentPage.jsx
│   │   ├── Success.jsx
│   │   ├── Profile.jsx
│   │   ├── History.jsx
│   │   ├── AdminDashboard.jsx
│   │   ├── RechargeType.jsx
│   │   ├── MobileInput.jsx
│   │   ├── Wallet.jsx
│   │   ├── Offers.jsx
│   │   ├── Contacts.jsx
│   │   ├── Notifications.jsx
│   │   ├── Support.jsx
│   │   ├── Analytics.jsx
│   │   ├── AutoRecharge.jsx
│   │   ├── BillPayment.jsx
│   │   ├── DTH.jsx
│   │   ├── Insurance.jsx
│   │   ├── QRScanner.jsx
│   │   └── Welcome.jsx
│   ├── context/
│   │   └── AppContext.jsx         # Global state (user, admin, transactions)
│   ├── config/
│   │   └── api.js                 # API base URL config
│   ├── services/
│   │   └── authService.js         # Auth API calls (login, register)
│   ├── data/
│   │   └── planData.js            # Static plan data (fallback)
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   └── database.js        # MongoDB connection
│   │   ├── middleware/
│   │   │   └── auth.js            # JWT middleware
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   ├── Admin.js
│   │   │   ├── Plan.js
│   │   │   └── Recharge.js
│   │   ├── routes/
│   │   │   ├── auth.js
│   │   │   ├── users.js
│   │   │   ├── plans.js
│   │   │   ├── recharges.js
│   │   │   ├── wallet.js
│   │   │   └── admin.js
│   │   ├── seeders/
│   │   │   └── planSeeder.js      # Seeds 60+ plans into DB
│   │   └── server.js
│   ├── .env
│   └── package.json
├── _redirects                     # SPA routing for Render
├── vite.config.js
├── tailwind.config.js
└── package.json
```

---

## Features

### User Features
- Register and login with phone number and password
- Browse recharge plans by operator (Jio, Airtel, Vi, BSNL)
- Filter plans by category (Popular, Unlimited, Data Packs, Annual, Talktime)
- Recharge without login (guest mode)
- Payment methods: UPI, Debit Card, Credit Card, Net Banking, Wallet
- View recharge history
- Manage profile
- Wallet balance

### Admin Features
- Admin login (email + password)
- View all users
- View all recharge transactions and revenue stats
- Add, edit, delete recharge plans
- Dashboard with total users, recharges, revenue, and success rate

---

## API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login with phone + password |
| POST | `/api/auth/login-email` | Login with email + password |

### Plans
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/plans` | Get all plans (supports `?operator=Jio&category=Popular`) |
| GET | `/api/plans/:id` | Get plan by ID |
| GET | `/api/plans/popular/all` | Get popular plans |

### Recharges
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/recharges` | Create recharge (auth or guest) |
| GET | `/api/recharges/my-recharges` | Get user's recharge history |

### Admin
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/admin/login` | Admin login |
| GET | `/api/admin/users` | Get all users |
| GET | `/api/admin/plans` | Get all plans |
| POST | `/api/admin/plans` | Add new plan |
| PUT | `/api/admin/plans/:id` | Update plan |
| DELETE | `/api/admin/plans/:id` | Delete plan |
| GET | `/api/admin/recharges` | Get all recharges |
| GET | `/api/admin/stats` | Get dashboard stats |

---

## Local Setup

### Prerequisites
- Node.js v18+
- MongoDB Atlas account (or local MongoDB)

### Frontend Setup

```bash
# Clone the repo
git clone https://github.com/Siva-Barath/PAYEASE--Frontend.git
cd PAYEASE--Frontend

# Install dependencies
npm install

# Create .env file
echo "VITE_API_URL=http://localhost:3001/api" > .env

# Run development server
npm run dev
```

Frontend runs on: http://localhost:5173

### Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create .env file
PORT=3001
MONGODB_URI=your_mongodb_atlas_uri
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
FRONTEND_URL=http://localhost:5173

# Run development server
npm run dev
```

Backend runs on: http://localhost:3001

### Seed Plans into Database

```bash
cd backend
node src/seeders/planSeeder.js
```

This inserts 60+ plans for all operators (Jio, Airtel, Vi, BSNL) across all categories.

---

## Environment Variables

### Frontend (.env)
```
VITE_API_URL=https://payease-backend-fmmh.onrender.com/api
```

### Backend (.env)
```
PORT=3001
MONGODB_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/payease
JWT_SECRET=your_secret_key
NODE_ENV=production
FRONTEND_URL=https://payease-frontend.onrender.com
```

---

## Deployment

### Frontend (Render Static Site)
- **Build Command**: `npm install && npm run build`
- **Publish Directory**: `dist`
- **Environment Variable**: `VITE_API_URL=https://payease-backend-fmmh.onrender.com/api`
- **Redirects/Rewrites**: `/* → /index.html` (for SPA routing)

### Backend (Render Web Service)
- **Start Command**: `node src/server.js`
- **Environment Variables**: Set all backend `.env` variables in Render dashboard

---

## Admin Login

```
Email: admin@gmail.com
Password: admin123
```

Navigate to `/login` → click "Admin Login" tab to access the admin dashboard.

---

## Application Routes

| Route | Description | Auth Required |
|-------|-------------|---------------|
| `/` | Home page | No |
| `/login` | User/Admin login | No |
| `/signup` | Register | No |
| `/plans` | Browse recharge plans | No |
| `/payment` | Payment page | No (guest allowed) |
| `/success` | Payment success | No |
| `/dashboard` | User dashboard | Yes |
| `/profile` | User profile | Yes |
| `/recharge` | Recharge type selection | Yes |
| `/admin` | Admin dashboard | Admin only |

---

## Supported Operators

| Operator | Categories |
|----------|-----------|
| Jio | Popular, Unlimited, Data Packs, Annual, Talktime |
| Airtel | Popular, Unlimited, Data Packs, Annual, Talktime |
| Vi | Popular, Unlimited, Data Packs, Annual, Talktime |
| BSNL | Popular, Unlimited, Data Packs, Annual, Talktime |
