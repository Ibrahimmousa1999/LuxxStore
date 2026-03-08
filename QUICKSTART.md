# 🚀 Quick Start Guide - LuxStore

## Start the Application

### 1. Start Backend (Terminal 1)
```bash
cd backend
php artisan serve
```
✅ Backend running at: `http://localhost:8000`

### 2. Start Frontend (Terminal 2)
```bash
cd frontend
npm run dev
```
✅ Frontend running at: `http://localhost:3000`

## 🔐 Login Credentials

### Admin Access
- Email: `admin@luxstore.com`
- Password: `password`
- Access: Full system control

### Merchant Access
- Email: `merchant1@luxstore.com` or `merchant2@luxstore.com`
- Password: `password`
- Access: Manage products and orders

### User Access
- Email: `user@luxstore.com`
- Password: `password`
- Access: Browse and purchase products

## 📋 What's Included

✅ **6 Sample Products** across 4 categories
✅ **4 User Accounts** (1 Admin, 2 Merchants, 1 User)
✅ **Complete Authentication** with Google OAuth support
✅ **Bilingual Support** (English/Arabic)
✅ **3 Role-Based Dashboards**
✅ **Shopping Cart & Checkout**
✅ **Order Management System**

## 🎯 Quick Test Flow

1. **Browse Products**: Visit `http://localhost:3000`
2. **Add to Cart**: Click on any product and add to cart
3. **Login**: Use any of the credentials above
4. **Checkout**: Complete a test order
5. **Dashboard**: View your role-specific dashboard

## 🛠️ Troubleshooting

### Database Issues
```bash
cd backend
php artisan migrate:fresh --seed
```

### Frontend Issues
```bash
cd frontend
rm -rf node_modules
npm install
npm run dev
```

### Clear Cache
```bash
cd backend
php artisan config:clear
php artisan cache:clear
php artisan route:clear
```

## 📱 Features to Explore

- **Multi-language**: Toggle between EN/AR in header
- **Product Filters**: Search, category, price range
- **Cart Management**: Add, remove, update quantities
- **Order Tracking**: View order status and history
- **Role Dashboards**: Different views for Admin/Merchant/User

## 🎨 Customization

### Change Colors
Edit `frontend/tailwind.config.js` - primary color theme

### Add Products
Login as Merchant → Dashboard → Add Product

### Manage Users
Login as Admin → Users Management

---

**Enjoy your LuxStore! 🎉**
