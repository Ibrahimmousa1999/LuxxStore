# LuxStore - Premium E-Commerce Platform

A complete full-stack e-commerce platform built with **Laravel** (backend) and **Vue.js** (frontend), featuring multi-role authentication (Admin, Merchant, User), Google OAuth login, and bilingual support (Arabic/English).

## 🚀 Features

### User Roles
- **Admin**: Full system control, manage users, merchants, products, and orders
- **Merchant**: Manage own products, view and process orders
- **User**: Browse products, place orders, track purchases

### Core Features
- ✅ Multi-role authentication system
- ✅ Google OAuth integration
- ✅ Bilingual support (Arabic/English)
- ✅ Product management with categories
- ✅ Shopping cart functionality
- ✅ Order management system
- ✅ Premium UI with TailwindCSS
- ✅ Responsive design
- ✅ RESTful API architecture

## 📋 Tech Stack

### Backend
- **Laravel 12** - PHP Framework
- **Laravel Sanctum** - API Authentication
- **Laravel Socialite** - OAuth Integration
- **Spatie Laravel Permission** - Role & Permission Management
- **MySQL** - Database

### Frontend
- **Vue.js 3** - Progressive JavaScript Framework
- **Vue Router** - Client-side routing
- **Pinia** - State management
- **Vite** - Build tool
- **TailwindCSS** - Utility-first CSS
- **Axios** - HTTP client
- **Vue I18n** - Internationalization
- **Lucide Vue** - Icon library

## 🛠️ Installation

### Prerequisites
- PHP >= 8.2
- Composer
- Node.js >= 18
- MySQL
- Git

### Backend Setup

1. **Navigate to backend directory**
```bash
cd backend
```

2. **Install PHP dependencies**
```bash
composer install
```

3. **Configure environment**
```bash
cp .env.example .env
```

4. **Update `.env` file with your database credentials**
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=luxstore
DB_USERNAME=root
DB_PASSWORD=

# Google OAuth (Get from Google Cloud Console)
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URI=http://localhost:8000/api/auth/google/callback

# Sanctum
SANCTUM_STATEFUL_DOMAINS=localhost:3000,127.0.0.1:3000
SESSION_DOMAIN=localhost
```

5. **Generate application key**
```bash
php artisan key:generate
```

6. **Run migrations**
```bash
php artisan migrate
```

7. **Seed database with sample data**
```bash
php artisan db:seed
```

8. **Start Laravel development server**
```bash
php artisan serve
```

Backend will run on `http://localhost:8000`

### Frontend Setup

1. **Navigate to frontend directory**
```bash
cd frontend
```

2. **Install Node dependencies**
```bash
npm install
```

3. **Start development server**
```bash
npm run dev
```

Frontend will run on `http://localhost:3000`

## 👥 Default Users

After seeding, you can login with these accounts:

### Admin
- **Email**: admin@luxstore.com
- **Password**: password

### Merchant 1
- **Email**: merchant1@luxstore.com
- **Password**: password

### Merchant 2
- **Email**: merchant2@luxstore.com
- **Password**: password

### Regular User
- **Email**: user@luxstore.com
- **Password**: password

## 🔑 Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable Google+ API
4. Create OAuth 2.0 credentials
5. Add authorized redirect URIs:
   - `http://localhost:8000/api/auth/google/callback`
   - `http://localhost:3000/auth/google/callback`
6. Copy Client ID and Client Secret to `.env` file

## 📁 Project Structure

```
luxstore/
├── backend/                 # Laravel Backend
│   ├── app/
│   │   ├── Http/
│   │   │   └── Controllers/
│   │   │       └── Api/
│   │   │           ├── AuthController.php
│   │   │           ├── ProductController.php
│   │   │           ├── CategoryController.php
│   │   │           └── OrderController.php
│   │   └── Models/
│   │       ├── User.php
│   │       ├── Product.php
│   │       ├── Category.php
│   │       ├── Order.php
│   │       └── OrderItem.php
│   ├── database/
│   │   ├── migrations/
│   │   └── seeders/
│   └── routes/
│       └── api.php
│
└── frontend/               # Vue.js Frontend
    ├── src/
    │   ├── assets/
    │   ├── components/
    │   ├── i18n/          # Translations
    │   ├── layouts/
    │   │   ├── MainLayout.vue
    │   │   ├── AuthLayout.vue
    │   │   └── DashboardLayout.vue
    │   ├── router/
    │   ├── stores/        # Pinia stores
    │   ├── utils/
    │   └── views/
    │       ├── Home.vue
    │       ├── Shop.vue
    │       ├── Cart.vue
    │       ├── Checkout.vue
    │       ├── ProductDetail.vue
    │       ├── auth/
    │       └── dashboard/
    │           ├── admin/
    │           ├── merchant/
    │           └── user/
    └── package.json
```

## 🌐 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login
- `POST /api/auth/logout` - Logout (Protected)
- `GET /api/auth/user` - Get authenticated user (Protected)
- `GET /api/auth/google/redirect` - Google OAuth redirect
- `POST /api/auth/google/callback` - Google OAuth callback

### Products
- `GET /api/products` - List all products
- `GET /api/products/{id}` - Get product details
- `POST /api/products` - Create product (Merchant/Admin)
- `PUT /api/products/{id}` - Update product (Merchant/Admin)
- `DELETE /api/products/{id}` - Delete product (Merchant/Admin)

### Categories
- `GET /api/categories` - List all categories
- `GET /api/categories/{id}` - Get category details
- `POST /api/categories` - Create category (Admin)
- `PUT /api/categories/{id}` - Update category (Admin)
- `DELETE /api/categories/{id}` - Delete category (Admin)

### Orders
- `GET /api/orders` - List orders (Role-based)
- `POST /api/orders` - Create order (Protected)
- `GET /api/orders/{id}` - Get order details (Protected)
- `PUT /api/orders/{id}` - Update order status (Merchant/Admin)
- `DELETE /api/orders/{id}` - Delete order (Admin)

## 🎨 Features by Role

### Admin Dashboard
- View all users, merchants, products, and orders
- Manage user accounts and roles
- Approve/reject merchant applications
- View analytics and statistics
- Full CRUD operations on all entities

### Merchant Dashboard
- Manage own products (Create, Read, Update, Delete)
- View and process orders for own products
- Track sales and earnings
- View analytics for own store

### User Dashboard
- Browse products with filters and search
- Add products to cart
- Place orders with multiple payment methods
- Track order status
- View order history
- Manage wishlist

## 🌍 Internationalization

The platform supports both English and Arabic languages. Users can switch between languages using the language toggle in the header.

Translation files are located in:
- `frontend/src/i18n/locales/en.json`
- `frontend/src/i18n/locales/ar.json`

## 🔒 Security Features

- Laravel Sanctum for API authentication
- CSRF protection
- Password hashing with bcrypt
- Role-based access control
- Input validation and sanitization
- SQL injection protection via Eloquent ORM

## 📦 Building for Production

### Backend
```bash
cd backend
composer install --optimize-autoloader --no-dev
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### Frontend
```bash
cd frontend
npm run build
```

The production build will be in the `frontend/dist` directory.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open-source and available under the MIT License.

## 📞 Support

For support, email support@luxstore.com or open an issue in the repository.

## 🙏 Acknowledgments

- Laravel Team
- Vue.js Team
- TailwindCSS Team
- All open-source contributors

---

**Built with ❤️ using Laravel & Vue.js**
#   L u x x S t o r e  
 