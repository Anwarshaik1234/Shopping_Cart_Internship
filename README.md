# ShopNova - Shopping Cart App

A simple e-commerce platform where users can browse products, add them to cart, and manage their shopping experience.

**How to login**:Create a account on clicking on Sign In,After Creating it you can use the Credentials for login



- Frontend: React app with Tailwind CSS for styling
- Backend: Node.js/Express API with MongoDB
- Auth: JWT-based authentication with single device login



Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file:
```
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

Start the server:
```bash
npm start
```
Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The app should now be running on `http://localhost:5173`

Features

- User registration and login
- Browse products
- Add/remove items from cart
- Single device session management
- Responsive design

 Tech Stack

Frontend
- React
- React Router
- Tailwind CSS
- Axios
- Lucide React (icons)

Backend
- Express.js
- MongoDB with Mongoose
- JWT for authentication
- bcryptjs for password hashing

 

Make sure MongoDB is running before starting the backend. The app uses port 5000 for backend and 5173 for frontend by default.