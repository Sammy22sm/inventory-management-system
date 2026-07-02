# 🏪 Inventory Management System

A modern, production-ready Inventory Management System built with React, Node.js, Express, PostgreSQL, and TypeScript. Designed for businesses selling physical products with comprehensive inventory, sales, purchases, and reporting features.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Database Schema](#database-schema)
- [Installation](#installation)
- [Configuration](#configuration)
- [API Documentation](#api-documentation)
- [User Roles & Permissions](#user-roles--permissions)
- [Deployment](#deployment)
- [Project Structure](#project-structure)

## ✨ Features

### 📊 Dashboard
- Real-time analytics and KPIs
- Sales metrics (today, monthly, total revenue)
- Inventory statistics (low stock, out of stock)
- Interactive charts (sales, revenue, top products)
- Profit and expense tracking

### 🏷️ Product Management
- Unlimited products with detailed attributes
- SKU, barcode, and QR code support
- Multiple pricing tiers (purchase, selling, wholesale, retail)
- Image management and bulk uploads
- Product variants (color, size, material)
- Automatic profit margin calculation

### 📦 Inventory Management
- Stock in/out tracking
- Warehouse transfers
- Stock adjustments and audits
- Damaged/expired goods tracking
- Returned items management
- Real-time stock levels
- Minimum/maximum stock alerts

### 🏭 Warehouse Management
- Multiple warehouse support
- Shelf location tracking
- Inter-warehouse transfers
- Inventory distribution

### 🛒 Sales Module
- POS interface with barcode scanner
- Shopping cart with discounts
- Multiple payment methods
- Split payments
- Receipt printing and email
- PDF invoices
- Customer loyalty points

### 📥 Purchase Module
- Purchase order creation and tracking
- Supplier management
- Automatic inventory updates
- Purchase invoices
- Order status tracking

### 👥 Customer Management
- Customer profiles
- Purchase history
- Loyalty points
- Credit balance tracking

### 👤 Supplier Management
- Supplier information
- Purchase history
- Outstanding balance tracking

### 💰 Expense Tracking
- Expense categories
- Receipt uploads
- Expense reports

### 📈 Reports & Analytics
- Sales reports
- Inventory reports
- Profit/loss analysis
- Customer reports
- Supplier reports
- Stock movement reports
- Export to PDF, Excel, CSV

### 🔐 Security
- JWT authentication with refresh tokens
- Role-based access control (RBAC)
- Password hashing (bcrypt)
- Rate limiting
- Input validation
- SQL injection protection
- XSS protection
- CSRF protection
- Audit logging

### 🎨 UI/UX
- Modern, responsive design
- Dark/light mode support
- Professional tables and forms
- Loading and error states
- Toast notifications
- Empty states
- Mobile-friendly

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **React Router v6** - Routing
- **React Query** - Data fetching and caching
- **Axios** - HTTP client
- **Recharts** - Data visualization
- **Framer Motion** - Animations
- **React Hot Toast** - Notifications
- **zustand** - State management

### Backend
- **Node.js** - Runtime
- **Express.js** - Web framework
- **TypeScript** - Type safety
- **Prisma** - ORM
- **PostgreSQL** - Database
- **JWT** - Authentication
- **bcryptjs** - Password hashing
- **joi** - Validation
- **express-rate-limit** - Rate limiting
- **pdfkit** - PDF generation
- **xlsx** - Excel import/export
- **qrcode** - QR code generation
- **jsbarcode** - Barcode generation
- **multer** - File uploads
- **cloudinary** - Cloud storage

### DevOps & Deployment
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration
- **PM2** - Process management
- **nginx** - Reverse proxy

## 🏗️ System Architecture

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────┐
│                      Client Layer (React)                    │
│  Dashboard │ Products │ Sales │ Inventory │ Reports │ ...  │
└────────────────────────────┬────────────────────────────────┘
                             │ HTTP/HTTPS
┌─────────────────────────────────────────────────────────────┐
│                   API Gateway / Nginx                        │
│              (Rate Limiting, CORS, SSL/TLS)                 │
└────────────────────────────┬────────────────────────────────┘
                             │
┌─────────────────────────────────────────────────────────────┐
│                   Backend Layer (Express)                    │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         Authentication & Authorization              │  │
│  │  (JWT, RBAC, Session Management)                   │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Business Logic Layer                   │  │
│  │  Products │ Inventory │ Sales │ Purchases │ ...    │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Validation & Error Handling            │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────────┬────────────────────────────────┘
                             │
┌─────────────────────────────────────────────────────────────┐
│                   Data Access Layer (Prisma)               │
└────────────────────────────┬────────────────────────────────┘
                             │
┌─────────────────────────────────────────────────────────────┐
│                      PostgreSQL Database                     │
│     (Normalized Schema, Indexes, Foreign Keys)             │
└─────────────────────────────────────────────────────────────┘
```

## 📊 Database Schema

### Core Tables
1. **users** - User accounts with roles
2. **products** - Product catalog
3. **categories** - Product categories (hierarchical)
4. **brands** - Product brands
5. **suppliers** - Supplier information
6. **customers** - Customer profiles
7. **warehouses** - Warehouse locations
8. **inventory** - Stock tracking
9. **sales** - Sales transactions
10. **sales_items** - Individual items in sales
11. **purchases** - Purchase orders
12. **purchase_items** - Items in purchase orders
13. **returns** - Return transactions
14. **expenses** - Expense tracking
15. **audit_logs** - System audit trail

[See Database Schema Documentation](./SCHEMA.md)

## 📁 Project Structure

```
inventory-management-system/
├── frontend/                          # React application
│   ├── src/
│   │   ├── components/               # Reusable components
│   │   ├── pages/                    # Page components
│   │   ├── services/                 # API services
│   │   ├── hooks/                    # Custom hooks
│   │   ├── store/                    # Zustand state
│   │   ├── types/                    # TypeScript types
│   │   ├── utils/                    # Utility functions
│   │   ├── styles/                   # Tailwind config
│   │   └── App.tsx
│   ├── public/
│   ├── package.json
│   ├── tsconfig.json
│   ├── tailwind.config.js
│   └── Dockerfile
│
├── backend/                           # Express application
│   ├── src/
│   │   ├── controllers/              # Route handlers
│   │   ├── services/                 # Business logic
│   │   ├── models/                   # Prisma models
│   │   ├── middlewares/              # Express middlewares
│   │   ├── routes/                   # API routes
│   │   ├── validators/               # Input validation
│   │   ├── utils/                    # Utility functions
│   │   ├── config/                   # Configuration
│   │   ├── types/                    # TypeScript types
│   │   └── server.ts
│   ├── prisma/
│   │   ├── schema.prisma             # Prisma schema
│   │   └── migrations/               # Database migrations
│   ├── package.json
│   ├── tsconfig.json
│   ├── .env.example
│   └── Dockerfile
│
├── docker-compose.yml                # Multi-container setup
├── nginx.conf                        # Nginx configuration
├── SCHEMA.md                         # Database schema docs
├── API.md                            # API documentation
├── INSTALLATION.md                   # Setup guide
├── DEPLOYMENT.md                     # Deployment guide
└── README.md                         # This file
```

## 🚀 Installation

### Prerequisites
- Node.js 18+ and npm
- PostgreSQL 14+
- Docker & Docker Compose (optional)
- Git

### Quick Start

#### Option 1: Local Development

1. **Clone the repository**
```bash
git clone https://github.com/Sammy22sm/inventory-management-system.git
cd inventory-management-system
```

2. **Setup Backend**
```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your database credentials
npx prisma migrate dev
npx prisma db seed
npm run dev
```

3. **Setup Frontend**
```bash
cd ../frontend
npm install
cp .env.example .env.local
# Edit .env.local with your API URL
npm start
```

4. **Access Application**
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- API Docs: http://localhost:5000/api/docs

#### Option 2: Docker Compose

```bash
docker-compose up -d
```

The application will be available at:
- Frontend: http://localhost:3000
- Backend: http://localhost:5000

## ⚙️ Configuration

### Backend Environment Variables

```env
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/inventory_db

# JWT
JWT_SECRET=your_secret_key_here
JWT_REFRESH_SECRET=your_refresh_secret_key_here
JWT_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

# Server
NODE_ENV=development
PORT=5000
API_URL=http://localhost:5000

# Frontend
FRONTEND_URL=http://localhost:3000

# File Upload
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password

# Logging
LOG_LEVEL=info
```

### Frontend Environment Variables

```env
REACT_APP_API_URL=http://localhost:5000
REACT_APP_API_TIMEOUT=30000
```

## 👥 User Roles & Permissions

| Role | Dashboard | Products | Sales | Inventory | Purchases | Reports | Users | Settings |
|------|-----------|----------|-------|-----------|-----------|---------|-------|----------|
| Super Admin | ✅ Full | ✅ Full | ✅ Full | ✅ Full | ✅ Full | ✅ Full | ✅ Full | ✅ Full |
| Manager | ✅ Full | ✅ View/Edit | ✅ View | ✅ Full | ✅ Full | ✅ Full | ❌ | ⚠️ Limited |
| Cashier | ⚠️ Limited | ✅ View | ✅ Full | ✅ View | ❌ | ⚠️ Limited | ❌ | ❌ |
| Store Keeper | ⚠️ Limited | ✅ View/Edit | ❌ | ✅ Full | ✅ View | ⚠️ Limited | ❌ | ❌ |

## 📚 API Documentation

The API follows RESTful principles with comprehensive documentation.

### Authentication
All endpoints (except login/register) require JWT token in the `Authorization` header:
```
Authorization: Bearer <your_token>
```

### Base URL
```
http://localhost:5000/api/v1
```

### Example Endpoints

**Authentication**
- `POST /auth/register` - User registration
- `POST /auth/login` - User login
- `POST /auth/refresh` - Refresh token
- `POST /auth/logout` - User logout

**Products**
- `GET /products` - List products (with pagination, filtering, sorting)
- `POST /products` - Create product
- `GET /products/:id` - Get product details
- `PUT /products/:id` - Update product
- `DELETE /products/:id` - Delete product
- `POST /products/import` - Bulk import
- `GET /products/export` - Bulk export

**Sales**
- `GET /sales` - List sales
- `POST /sales` - Create sale
- `GET /sales/:id` - Get sale details
- `POST /sales/:id/cancel` - Cancel sale

**Inventory**
- `GET /inventory/stock` - Stock levels
- `POST /inventory/stock-in` - Add stock
- `POST /inventory/stock-out` - Remove stock
- `POST /inventory/transfer` - Transfer between warehouses

[See Complete API Documentation](./API.md)

## 🔐 Security Features

- ✅ JWT authentication with refresh tokens
- ✅ Bcrypt password hashing (10 rounds)
- ✅ Role-based access control (RBAC)
- ✅ Rate limiting (15 requests/min per IP)
- ✅ Input validation (Joi schemas)
- ✅ SQL injection protection (Prisma parameterized queries)
- ✅ XSS protection (helmet, content-security-policy)
- ✅ CSRF protection (CSRF tokens)
- ✅ CORS enabled with whitelist
- ✅ Audit logging for sensitive operations
- ✅ Secure headers (helmet)
- ✅ Password complexity requirements

## 🐳 Docker Deployment

### Development
```bash
docker-compose -f docker-compose.yml up -d
```

### Production
```bash
docker-compose -f docker-compose.prod.yml up -d
```

## 📦 Deployment

### Prerequisites
- AWS Account (or any cloud provider)
- Docker & Docker Compose
- SSL Certificate

### Deploy to AWS EC2

[See Deployment Guide](./DEPLOYMENT.md)

## 📖 Documentation

- [Database Schema](./SCHEMA.md) - Complete database design and relationships
- [API Documentation](./API.md) - All endpoints with examples
- [Installation Guide](./INSTALLATION.md) - Detailed setup instructions
- [Deployment Guide](./DEPLOYMENT.md) - Production deployment steps
- [Architecture Document](./ARCHITECTURE.md) - System design and architecture

## 🧪 Testing

```bash
# Backend tests
cd backend
npm run test
npm run test:coverage

# Frontend tests
cd ../frontend
npm run test
npm run test:coverage
```

## 📊 Database Migrations

### Create Migration
```bash
cd backend
npx prisma migrate dev --name migration_name
```

### Apply Migrations
```bash
npx prisma migrate deploy
```

### Reset Database (Development Only)
```bash
npx prisma migrate reset
```

## 🎯 Development Workflow

1. Create a feature branch
2. Make changes
3. Run tests
4. Commit with descriptive messages
5. Push to repository
6. Create pull request
7. Code review
8. Merge to main

## 📝 License

MIT License - See LICENSE file for details

## 🤝 Contributing

Contributions are welcome! Please follow the code style and submit pull requests.

## 📧 Support

For issues and questions, please open a GitHub issue.

## 🎉 Features Roadmap

- [ ] Mobile app (React Native)
- [ ] Advanced analytics
- [ ] AI-powered inventory forecasting
- [ ] Multi-language support (i18n)
- [ ] Multi-currency support
- [ ] Integration with accounting software
- [ ] API integrations (Shopify, WooCommerce)
- [ ] WhatsApp/Telegram notifications
- [ ] Mobile barcode scanner app

---

**Built with ❤️ for inventory management excellence**
