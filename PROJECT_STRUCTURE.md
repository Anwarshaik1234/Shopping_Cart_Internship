# 📁 ShopNova - Complete Project Structure

```
shopping-cart-app/
│
├── 📄 README.md                    # Comprehensive documentation
├── 📄 QUICKSTART.md               # 5-minute setup guide
├── 📄 .gitignore                  # Git ignore patterns
│
├── 🔧 backend/                    # Node.js + Express Backend
│   ├── 📦 package.json
│   ├── 🔐 .env                    # Environment variables
│   ├── 🚀 server.js               # Main server file
│   │
│   ├── 📂 models/                 # Mongoose Models
│   │   ├── User.js               # User model with token field ⭐
│   │   ├── Item.js               # Product model
│   │   ├── Cart.js               # Shopping cart model
│   │   └── Order.js              # Order model
│   │
│   ├── 📂 middleware/             # Express Middleware
│   │   └── auth.js               # JWT authentication ⭐
│   │
│   └── 📂 routes/                 # API Routes
│       ├── userRoutes.js         # Auth endpoints ⭐
│       ├── itemRoutes.js         # Product endpoints
│       ├── cartRoutes.js         # Cart endpoints
│       └── orderRoutes.js        # Order endpoints
│
└── 🎨 frontend/                   # React + Vite Frontend
    ├── 📦 package.json
    ├── ⚙️ vite.config.js
    ├── ⚙️ tailwind.config.js      # Custom design system
    ├── ⚙️ postcss.config.js
    ├── 📄 index.html
    │
    └── 📂 src/
        ├── 🎨 index.css           # Tailwind + Custom styles
        ├── ⚛️ main.jsx            # React entry point
        ├── ⚛️ App.jsx             # Main app component
        │
        ├── 📂 components/         # Reusable Components
        │   └── Navbar.jsx         # Navigation bar
        │
        ├── 📂 pages/              # Page Components
        │   ├── Login.jsx          # Auth page ⭐
        │   ├── Home.jsx           # Product listing
        │   ├── Cart.jsx           # Shopping cart
        │   └── Orders.jsx         # Order history
        │
        ├── 📂 hooks/              # Custom React Hooks
        │   └── useAuth.js         # Authentication hook
        │
        └── 📂 utils/              # Utilities
            └── api.js             # Axios instance ⭐
```

---

## 🌟 Key Features by File

### Backend

#### 🔐 **User.js** - Single Device Session
```javascript
token: { type: String, default: null }  // Active session token
```

#### 🛡️ **auth.js** - Token Validation
- Validates JWT token
- Checks token against database
- Prevents multi-device login

#### 🚪 **userRoutes.js** - Authentication
- `POST /api/users` - Register
- `POST /api/users/login` - Login (single-device check)
- `POST /api/users/logout` - Logout (clear token)

#### 🛍️ **itemRoutes.js** - Products
- `GET /api/items` - List products
- `POST /api/items/seed` - Add sample data

#### 🛒 **cartRoutes.js** - Shopping Cart
- `GET /api/carts` - Get user cart
- `POST /api/carts` - Add to cart
- `PUT /api/carts/:id` - Update quantity
- `DELETE /api/carts/:id` - Remove item

#### 📦 **orderRoutes.js** - Orders
- `GET /api/orders` - Order history
- `POST /api/orders` - Checkout

### Frontend

#### 🎨 **Login.jsx** - Beautiful Auth
- Register/Login toggle
- Single-device error handling ⭐
- Animated UI with gradients

#### 🏠 **Home.jsx** - Product Grid
- Category filtering
- Real-time search
- Product cards with animations

#### 🛒 **Cart.jsx** - Shopping Cart
- Quantity management
- Real-time total calculation
- Checkout flow

#### 📦 **Orders.jsx** - Order Tracking
- Order history
- Status tracking
- Beautiful order cards

#### 🔌 **api.js** - HTTP Client
- Axios interceptors
- Auto token injection
- Session expiry handling ⭐

---

## 🎯 Single-Device Flow

```
1. User Login (Browser A)
   └─> Generate JWT
       └─> Save to user.token in DB ✅

2. Same User Login Attempt (Browser B)
   └─> Check if user.token exists ❓
       └─> Token exists → Reject ❌
           └─> Show error popup

3. User Logout (Browser A)
   └─> Clear user.token in DB ✅
       └─> Now can login from Browser B ✅
```

---

## 🎨 Design System

### Colors
- **Primary**: Blue gradient (#0ea5e9 → #0284c7)
- **Accent**: Purple/Pink (#d946ef → #c026d3)
- **Success**: Green (#10b981)
- **Error**: Red (#ef4444)

### Animations
- `fade-in` - Smooth opacity transition
- `slide-up` - Bottom to top entrance
- `bounce-slow` - Subtle bounce effect
- `shimmer` - Loading placeholder

### Components
- `btn-primary` - Gradient primary button
- `btn-secondary` - Outlined button
- `btn-accent` - Purple accent button
- `card` - Elevated white card
- `input-field` - Styled input
- `badge` - Rounded label

---

## 📊 Database Schema

### Users
```
{
  username: String (unique),
  email: String (unique),
  password: String (hashed),
  token: String (nullable),      ⭐ For single-device
  createdAt: Date
}
```

### Items
```
{
  name: String,
  description: String,
  price: Number,
  image: String (URL),
  category: String,
  stock: Number,
  createdAt: Date
}
```

### Carts
```
{
  user: ObjectId (ref: User),
  items: [{
    item: ObjectId (ref: Item),
    quantity: Number
  }],
  updatedAt: Date
}
```

### Orders
```
{
  user: ObjectId (ref: User),
  items: [{
    item: ObjectId (ref: Item),
    quantity: Number,
    price: Number
  }],
  totalAmount: Number,
  status: String,
  createdAt: Date
}
```

---

## ⭐ = Critical for Single-Device Feature

Built with modern best practices and jaw-dropping UI! 🚀
