# Lumora Server

Lumora Server is the backend API for the Lumora eCommerce platform. It provides
authentication, customer and admin management, product catalog services,
shopping carts, orders, payments, refunds, coupons, reviews, return requests,
analytics, email delivery, image uploads, and PDF generation.

This repository contains the **Node.js/Express API**. The Next.js client is
maintained in a separate repository.

## Tech Stack

- Node.js
- Express
- TypeScript
- MongoDB and Mongoose
- JWT authentication
- bcrypt
- Cookie-based access and refresh tokens
- Cloudinary
- Nodemailer
- SSLCommerz
- Puppeteer Core and Sparticuz Chromium
- Multer
- CORS

## Features

### Customer

- Local and social authentication
- Account confirmation and password reset
- Customer profile, billing address, and shipping address management
- Persistent cart support for guests and logged-in customers
- Product search, filtering, categories, and product collections
- Product reviews and helpful votes
- Order placement, tracking, history, and cancellation
- Return request creation and invoice access
- Coupon application

### Admin

- Role-based admin authentication
- Super admin and demo admin seeding
- Customer activation, blocking, and deletion
- Product creation, editing, cloning, and bulk deletion
- Product collection management
- Coupon creation, expiration, and deletion
- Order shipping, delivery, cancellation, and archiving
- Review approval and moderation
- Return request approval and rejection
- Payment history and full or partial refunds
- Revenue, sales, customer, payment, and order analytics

## Architecture

The API uses an Express route-to-controller-to-service structure organized by
feature module.

```text
src/
  app/
    classes/
    middlewares/
    modules/
    shared/
  config/
  types/
  utils/
seed/
env/
dist/
```

### API Base

The API is mounted under:

```text
/api/<API_VERSION>
```

For example, if `API_VERSION=v1`, the base URL is:

```text
http://localhost:5000/api/v1
```

The server also exposes:

- `GET /` - Server home page
- `GET /health` - Health check

### Main API Modules

- `/categories`
- `/cloudinary`
- `/products`
- `/users`
- `/customers`
- `/auth`
- `/reviews`
- `/cart`
- `/orders`
- `/payments`
- `/product-collections`
- `/coupons`
- `/return-requests`
- `/analytics`

Protected routes use access and refresh authentication cookies and verify
customer, admin, or super admin roles.

## Getting Started

### Prerequisites

- Node.js 20 or newer
- npm
- MongoDB
- Cloudinary account
- SMTP email credentials
- SSLCommerz credentials

### Install

```bash
git clone https://github.com/Nashiuz-Zaman/lumora-server.git
cd lumora-server
npm install
```

### Environment

Create `env/.env` in the project root:

```env
# Client URLs
PROD_CLIENT_DOMAIN=https://example-client-domain.com
PROD_CLIENT_URL=https://example-client-domain.com
DEV_CLIENT_DOMAIN=http://localhost:3000
DEV_CLIENT_URL=http://localhost:3000

# Server
PORT=5000
NODE_ENV=development

# MongoDB
MONGO_URI=mongodb://127.0.0.1:27017/lumora

# JWT secrets
ACCESS_TOKEN_SECRET=YOUR_ACCESS_TOKEN_SECRET
REFRESH_TOKEN_SECRET=YOUR_REFRESH_TOKEN_SECRET
CART_TOKEN_SECRET=YOUR_CART_TOKEN_SECRET

# API
API_VERSION=v1

# Admin accounts
SUPERADMIN_EMAIL=super.admin@example.com
SUPERADMIN_PASSWORD=YOUR_SUPERADMIN_PASSWORD
DEMOADMIN_EMAIL=demo.admin@example.com
DEMOADMIN_PASSWORD=YOUR_DEMO_ADMIN_PASSWORD

# SMTP
SMTP_USER_EMAIL=YOUR_SMTP_EMAIL
SMTP_APP_PASSWORD=YOUR_SMTP_APP_PASSWORD

# Cloudinary
CLOUDINARY_CLOUD_NAME=YOUR_CLOUD_NAME
CLOUDINARY_API_KEY=YOUR_API_KEY
CLOUDINARY_API_SECRET=YOUR_API_SECRET

# SSLCommerz
SSL_STORE_ID=YOUR_STORE_ID
SSL_STORE_PASS=YOUR_STORE_PASSWORD
```

Start the development server:

```bash
npm run dev
```

The server uses `http://localhost:5000` by default.

## Initial Data Seeding

When `NODE_ENV` is not `production`, server startup automatically creates:

- Customer, admin, and super admin roles
- The configured super admin account
- The configured demo admin account

Categories and product collections can be seeded manually:

```bash
npm run seed:categories
npm run seed:productCollections
npm run seed:backupProductCollections
```

To run all three seed scripts:

```bash
npm run seed:all
```

Only run seed scripts intentionally. Production startup does not run the
automatic admin seed.

## Available Scripts

```bash
npm run dev                        # Start the development server with watch mode
npm run check-code                 # Run TypeScript type checking
npm run build                      # Create the dist folder
npm start                          # Run the compiled production server
npm run seed:categories            # Seed categories
npm run seed:productCollections    # Seed product collections
npm run seed:backupProductCollections
npm run seed:all                   # Run all seed scripts
```

## Production Build

```bash
npm run build
npm start
```

Set `NODE_ENV=production` and provide production client URLs and service
credentials in `env/.env` when deploying.

## Notes

- MongoDB must be accessible before the server starts.
- CORS allows the production client URL, the configured deployment URL, and
  SSLCommerz callback origins. Localhost is also allowed outside production.
- Authentication is stored in HTTP cookies.
- Runtime code uses TypeScript path aliases such as `@app`, `@config`, and
  `@utils`, resolved during the build by `tsc-alias`.
- Global errors include stack details in development and hide non-operational
  error details in production.
- The repository includes a Vercel configuration for deployment-related cache
  headers.

## Author

Developed by **Nashiuz Zaman**

## License

This project is licensed under the [MIT License](LICENSE).
