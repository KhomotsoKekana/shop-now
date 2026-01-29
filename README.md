# Shop - Modern E-Commerce Platform

A full-stack e-commerce application built with Next.js, featuring a product catalog, user authentication, shopping cart, and an admin dashboard for managing products and users.

## Features

- 🛍️ **Product Catalog**: Browse products by category with detailed product pages
- 🔐 **User Authentication**: Sign up, login, and secure user management with JWT and bcrypt
- 🛒 **Shopping Cart**: Add products to cart with persistent cart management
- 👥 **User Management**: View and manage user accounts (admin only)
- 📦 **Product Management**: Create, read, update, and delete products (admin dashboard)
- 📊 **Admin Dashboard**: Comprehensive dashboard with charts and product analytics
- 📱 **Responsive Design**: Mobile-friendly UI built with Tailwind CSS
- 🔍 **Related Products**: Discover similar products on product detail pages
- 📧 **Contact Form**: Customer contact form integration with Formspree

## Tech Stack

### Frontend
- **Next.js**: React framework with App Router
- **Tailwind CSS**: Utility-first CSS framework
- **Axios**: HTTP client for API requests
- **React Icons**: Icon library
- **React Hot Toast**: Toast notifications
- **Chart.js & React-ChartJS-2**: Data visualization for dashboard

### Backend
- **Next.js API Routes**: Serverless backend functions
- **MongoDB & Mongoose**: Database and ODM
- **Firebase**: Authentication and storage
- **JWT**: Secure token-based authentication
- **Bcrypt**: Password hashing

### Tools & Libraries
- **Headless UI**: Unstyled, accessible components
- **Heroicons**: Beautiful SVG icons
- **Lodash**: Utility functions
- **Formspree**: Contact form backend

## Project Structure

```
shop/
├── app/                          # Next.js App Router pages
│   ├── api/                      # API routes
│   │   ├── allproducts/         # Get all products
│   │   ├── product/             # Product CRUD operations
│   │   ├── category/            # Category management
│   │   ├── cart/                # Cart operations
│   │   ├── login/ & logout/     # Authentication
│   │   └── signup/              # User registration
│   ├── dashboard/               # Admin dashboard
│   ├── products/                # Product detail pages
│   ├── category/                # Category pages
│   ├── loginpage/ & signupPage/ # Auth pages
│   └── contact/                 # Contact page
├── components/                   # Reusable React components
│   ├── Header.js               # Navigation header
│   ├── HomeProducts.js         # Product grid
│   ├── SideCart.js             # Shopping cart sidebar
│   └── ...                     # Other components
├── Context/                      # React Context providers
│   ├── Context.js              # Main app context (auth, user)
│   ├── CartProvider.js         # Cart state management
│   ├── AdminProvider.js        # Admin functionality
│   └── Firebase.js             # Firebase configuration
├── db/                          # Database configuration
├── models/                      # MongoDB schemas
│   ├── User.js
│   ├── Product.js
│   ├── Cart.js
│   └── Order.js
├── utils/                       # Utility functions
├── public/                      # Static assets
├── middleware.js               # Next.js middleware
├── next.config.js              # Next.js configuration
├── tailwind.config.js          # Tailwind CSS config
└── package.json
```

## Getting Started

### Prerequisites
- Node.js 18+ and npm/yarn
- MongoDB database
- Firebase project (for authentication)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd shop
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
Create a `.env.local` file in the root directory with the following variables:
```
NEXT_PUBLIC_MONGODB_URI=<your-mongodb-uri>
NEXT_PUBLIC_FIREBASE_API_KEY=<your-firebase-key>
# Add other Firebase config variables as needed
```

4. Run the development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint

## Key Features Explained

### Authentication
- Users can sign up with email and password
- Passwords are hashed using bcrypt for security
- JWT tokens manage user sessions
- Firebase integration for additional auth support

### Shopping Cart
- Add/remove products from cart
- View cart items in sidebar
- Persistent cart data
- Cart item management via dedicated API

### Admin Dashboard
- View all products with analytics
- Create new products
- Manage product inventory
- View and manage user accounts
- Dashboard analytics with charts

### Product Management
- Browse products by category
- View related products
- Detailed product pages with descriptions
- Category-based filtering

## API Endpoints

### Products
- `GET /api/allproducts` - Get all products
- `GET /api/product` - Get product by ID
- `POST /api/product` - Create product (admin)
- `PUT /api/product/[_id]` - Update product (admin)

### Users
- `POST /api/signup` - Register new user
- `POST /api/login` - User login
- `POST /api/logout` - User logout
- `GET /api/alluser` - Get all users (admin)

### Cart
- `POST /api/cart` - Add to cart
- `GET /api/cart` - Get cart items
- `DELETE /api/cart-item` - Remove from cart

### Categories
- `GET /api/category` - Get all categories
- `GET /api/category/[cate]` - Get products by category

## Database Models

### User Model
- Email, password (hashed), name
- User role (customer/admin)
- Order history

### Product Model
- Name, description, price
- Category, inventory
- Images, timestamps

### Cart Model
- User reference
- Product references with quantities

### Order Model
- User reference
- Products and quantities
- Order status and timestamps

## Development Notes

- The app uses Next.js 13+ App Router (not Pages Router)
- Client-side components use `"use client"` directive
- Context API is used for global state management
- Tailwind CSS is configured for utility-first styling
- Middleware handles authentication checks

## Future Enhancements

- Payment gateway integration (Stripe)
- Order tracking system
- Product reviews and ratings
- Wishlist functionality
- Advanced search and filters
- Email notifications

## License

This project is private. All rights reserved.

---

For questions or issues, please contact the project maintainer.
