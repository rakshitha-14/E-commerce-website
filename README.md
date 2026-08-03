# 🛒 E-Commerce Web Application

## 📌 Project Overview

The **E-Commerce Web Application** is a full-stack web application developed using the **MERN Stack (MongoDB, Express.js, React.js, and Node.js)**. It allows users to browse products, add items to a shopping cart, place orders, and track order status. The application also includes secure authentication using JWT and role-based access control for administrators to manage products and orders.

---

## 🚀 Features

### 👤 User Features

* User Registration and Login
* Secure JWT Authentication
* Browse Products
* View Product Details
* Add Products to Cart
* Update Cart Quantity
* Checkout and Place Orders
* View Order History
* Track Order Status

### 🔐 Admin Features

* Admin Login
* Add New Products
* Update Product Details
* Delete Products
* View Customer Orders
* Update Order Status
* Manage Product Inventory

---

## 🛠️ Tech Stack

### Frontend

* React.js
* React Router DOM
* Axios
* Bootstrap / CSS

### Backend

* Node.js
* Express.js
* JWT Authentication
* bcryptjs

### Database

* MongoDB
* Mongoose

### Development Tools

* Visual Studio Code
* Postman
* Git & GitHub
* MongoDB Compass

---

## 📂 Project Structure

```text
ecommerce-app/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── services/
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── .env
│   ├── server.js
│   └── package.json
│
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/ecommerce-app.git
```

### 2. Navigate to the Project Folder

```bash
cd ecommerce-app
```

### 3. Install Backend Dependencies

```bash
cd server
npm install
```

### 4. Install Frontend Dependencies

```bash
cd ../client
npm install
```

---

## ▶️ Run the Application

### Start the Backend

```bash
cd server
npm run dev
```

Backend runs at:

```
http://localhost:5000
```

### Start the Frontend

Open another terminal.

```bash
cd client
npm start
```

Frontend runs at:

```
http://localhost:3000
```

---

## 🔑 Environment Variables

Create a `.env` file inside the `server` folder.

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/ecommerce
JWT_SECRET=your_secret_key
```

---

## 📡 API Endpoints

### Authentication

| Method | Endpoint             | Description         |
| ------ | -------------------- | ------------------- |
| POST   | `/api/auth/register` | Register a new user |
| POST   | `/api/auth/login`    | User login          |

### Products

| Method | Endpoint            | Description            |
| ------ | ------------------- | ---------------------- |
| GET    | `/api/products`     | Get all products       |
| GET    | `/api/products/:id` | Get product by ID      |
| POST   | `/api/products`     | Create product (Admin) |
| PUT    | `/api/products/:id` | Update product (Admin) |
| DELETE | `/api/products/:id` | Delete product (Admin) |

### Orders

| Method | Endpoint          | Description         |
| ------ | ----------------- | ------------------- |
| POST   | `/api/orders`     | Place an order      |
| GET    | `/api/orders`     | View orders         |
| PUT    | `/api/orders/:id` | Update order status |

---

## 🔒 Authentication & Authorization

* Passwords are encrypted using **bcryptjs**.
* Authentication is implemented using **JSON Web Tokens (JWT)**.
* Role-Based Access Control (RBAC):

  * **User:** Browse products, add to cart, place orders.
  * **Admin:** Manage products and orders.

---

## 📸 Screenshots

Add screenshots of the following pages after completing the project:

* Home Page
* Login Page
* Registration Page
* Product Catalog
* Shopping Cart
* Checkout Page
* Admin Dashboard
* Order Management

---

## 🌟 Future Enhancements

* Product Search and Filters
* Wishlist
* Product Reviews and Ratings
* Payment Gateway Integration (Stripe/Razorpay)
* Email Notifications
* Product Image Upload
* Responsive Mobile Design
* Sales Dashboard and Analytics

---

## 📚 Learning Outcomes

This project demonstrates:

* Full-stack web development using the MERN stack
* RESTful API development with Express.js
* MongoDB database integration
* JWT-based authentication
* Role-based authorization
* CRUD operations
* React state management
* API integration using Axios
* Real-world e-commerce workflow implementation

---

## 👨‍💻 Author

**Rakshitha K**

B.Tech – Computer Science and Engineering

Kishkinda University

---

## 📄 License

This project is developed for educational and learning purposes.
