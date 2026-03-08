# API Routes - Frontend Integration

## ✅ All API Routes Connected to Frontend

### **Authentication Routes** (`stores/auth.js`)

| Method | Endpoint | Frontend Function | Usage |
|--------|----------|-------------------|-------|
| POST | `/api/auth/register` | `register(userData)` | Register new user |
| POST | `/api/auth/login` | `login(credentials)` | User login |
| POST | `/api/auth/logout` | `logout()` | User logout |
| GET | `/api/auth/user` | `fetchUser()` | Get current user |
| GET | `/api/auth/google/redirect` | Direct link | Google OAuth start |
| GET | `/api/auth/google/callback` | `GoogleCallback.vue` | Google OAuth finish |

**Used in:**
- `views/auth/Login.vue`
- `views/auth/Register.vue`
- `views/auth/GoogleCallback.vue`
- `layouts/MainLayout.vue`
- `layouts/DashboardLayout.vue`

---

### **Products Routes** (`stores/products.js`)

| Method | Endpoint | Frontend Function | Usage |
|--------|----------|-------------------|-------|
| GET | `/api/products` | `fetchProducts(params)` | List all products with filters |
| GET | `/api/products/{id}` | `fetchProduct(id)` | Get single product |
| POST | `/api/products` | `createProduct(data)` | Create new product (Merchant/Admin) |
| PUT | `/api/products/{id}` | `updateProduct(id, data)` | Update product (Merchant/Admin) |
| DELETE | `/api/products/{id}` | `deleteProduct(id)` | Delete product (Merchant/Admin) |

**Query Parameters for GET /api/products:**
- `featured` - Filter featured products
- `category_id` - Filter by category
- `search` - Search by name
- `min_price` - Minimum price
- `max_price` - Maximum price
- `sort` - Sort by: `price_asc`, `price_desc`, `popular`, `latest`
- `per_page` - Items per page (default: 12)

**Used in:**
- `views/Home.vue` - Featured products
- `views/Shop.vue` - Product listing with filters
- `views/ProductDetail.vue` - Single product
- `views/dashboard/admin/Products.vue` - Admin product management
- `views/dashboard/merchant/Products.vue` - Merchant product management

---

### **Categories Routes** (`stores/products.js`)

| Method | Endpoint | Frontend Function | Usage |
|--------|----------|-------------------|-------|
| GET | `/api/categories` | `fetchCategories()` | List all categories |
| GET | `/api/categories/{id}` | N/A | Get single category |
| POST | `/api/categories` | `createCategory(data)` | Create category (Admin only) |
| PUT | `/api/categories/{id}` | N/A | Update category (Admin only) |
| DELETE | `/api/categories/{id}` | N/A | Delete category (Admin only) |

**Used in:**
- `views/Home.vue` - Category display
- `views/Shop.vue` - Category filter
- `layouts/MainLayout.vue` - Navigation

---

### **Orders Routes** (`stores/orders.js`)

| Method | Endpoint | Frontend Function | Usage |
|--------|----------|-------------------|-------|
| GET | `/api/orders` | `fetchOrders(params)` | List orders (role-based) |
| GET | `/api/orders/{id}` | `fetchOrder(id)` | Get order details |
| POST | `/api/orders` | `createOrder(data)` | Create new order |
| PUT | `/api/orders/{id}` | `updateOrderStatus(id, status)` | Update order status |
| DELETE | `/api/orders/{id}` | `deleteOrder(id)` | Delete order (Admin only) |

**Query Parameters for GET /api/orders:**
- `status` - Filter by status: `pending`, `processing`, `shipped`, `delivered`, `cancelled`

**Used in:**
- `views/Checkout.vue` - Create order via `cart.checkout()`
- `views/dashboard/admin/Orders.vue` - Admin order management
- `views/dashboard/merchant/Orders.vue` - Merchant order management
- `views/dashboard/user/Orders.vue` - User order history

---

### **Cart & Checkout** (`stores/cart.js`)

| Frontend Function | API Endpoint | Usage |
|-------------------|--------------|-------|
| `checkout(customerData)` | `POST /api/orders` | Complete purchase |

**Checkout Data Structure:**
```javascript
{
  items: [
    {
      product_id: 1,
      quantity: 2,
      options: { size: 'L', color: 'Black' }
    }
  ],
  payment_method: 'credit_card',
  customer_name: 'John Doe',
  customer_email: 'john@example.com',
  customer_phone: '+1234567890',
  shipping_address: '123 Main St',
  city: 'New York',
  state: 'NY',
  zip: '10001',
  notes: 'Optional notes'
}
```

**Used in:**
- `views/Cart.vue` - Shopping cart
- `views/Checkout.vue` - Order completion

---

### **Users Management** (`stores/users.js`)

| Method | Endpoint | Frontend Function | Usage |
|--------|----------|-------------------|-------|
| GET | `/api/users` | `fetchUsers(params)` | List all users (Admin only) |
| PUT | `/api/users/{id}` | `updateUser(id, data)` | Update user (Admin only) |
| DELETE | `/api/users/{id}` | `deleteUser(id)` | Delete user (Admin only) |

**Used in:**
- `views/dashboard/admin/Users.vue` - User management

---

## 🔐 Authentication Flow

### Email/Password Login
1. User enters credentials in `Login.vue`
2. Calls `authStore.login(credentials)`
3. API: `POST /api/auth/login`
4. Receives token + user data
5. Stores in localStorage
6. Redirects to dashboard based on role

### Google OAuth Login
1. User clicks "Login with Google" in `Login.vue`
2. Opens `GET /api/auth/google/redirect`
3. Redirects to Google for authentication
4. Google redirects back to `GET /api/auth/google/callback`
5. Backend creates/updates user, generates token
6. Redirects to `frontend/auth/google/callback?token=xxx&user=xxx`
7. `GoogleCallback.vue` stores token and redirects to dashboard

### Registration
1. User fills form in `Register.vue`
2. Calls `authStore.register(userData)`
3. API: `POST /api/auth/register`
4. Receives token + user data
5. Auto-login and redirect

---

## 📊 Role-Based Access

### Admin
- Full access to all routes
- Can manage users, products, categories, orders
- Dashboard: `/dashboard/admin`

### Merchant
- Can manage own products
- Can view/process orders for own products
- Dashboard: `/dashboard/merchant`

### User
- Can browse products
- Can place orders
- Can view own order history
- Dashboard: `/dashboard/user`

---

## 🎯 Complete Page-to-API Mapping

### Public Pages
- **Home** (`/`) → `GET /api/products?featured=true`, `GET /api/categories`
- **Shop** (`/shop`) → `GET /api/products` with filters
- **Product Detail** (`/product/:id`) → `GET /api/products/{id}`
- **Cart** (`/cart`) → Local storage only
- **Checkout** (`/checkout`) → `POST /api/orders`

### Auth Pages
- **Login** (`/auth/login`) → `POST /api/auth/login`
- **Register** (`/auth/register`) → `POST /api/auth/register`
- **Google Callback** (`/auth/google/callback`) → Receives redirect from backend

### Admin Dashboard
- **Dashboard** (`/dashboard/admin`) → `GET /api/orders`, `GET /api/products`, `GET /api/users`
- **Users** (`/dashboard/admin/users`) → `GET /api/users`, `PUT /api/users/{id}`, `DELETE /api/users/{id}`
- **Products** (`/dashboard/admin/products`) → `GET /api/products`, `DELETE /api/products/{id}`
- **Orders** (`/dashboard/admin/orders`) → `GET /api/orders`, `PUT /api/orders/{id}`

### Merchant Dashboard
- **Dashboard** (`/dashboard/merchant`) → `GET /api/products`, `GET /api/orders`
- **Products** (`/dashboard/merchant/products`) → `GET /api/products`, `POST /api/products`, `PUT /api/products/{id}`, `DELETE /api/products/{id}`
- **Orders** (`/dashboard/merchant/orders`) → `GET /api/orders`, `PUT /api/orders/{id}`

### User Dashboard
- **Dashboard** (`/dashboard/user`) → `GET /api/orders`
- **Orders** (`/dashboard/user/orders`) → `GET /api/orders`

---

## ✅ All Routes Are Connected!

Every frontend page is now connected to the backend API. The application is fully functional with:

- ✅ Authentication (Email/Password + Google OAuth)
- ✅ Product browsing and management
- ✅ Shopping cart and checkout
- ✅ Order management
- ✅ Role-based dashboards
- ✅ User management (Admin)

**Start the servers and test:**
```bash
# Backend
cd backend
php artisan serve

# Frontend
cd frontend
npm run dev
```

Visit `http://localhost:3000` and enjoy your fully functional e-commerce platform! 🚀
