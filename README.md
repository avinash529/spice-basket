# Spice Basket

A Laravel 12 e-commerce application for a Kerala spices storefront. The project includes customer shopping flows, account features, order management, and separate admin and wholesale areas.

## Features

### Storefront
- Homepage and product catalogue
- Product detail pages using product slugs
- Spice guide, offers, gift boxes, and blog pages
- Corporate gift box information and inquiry form
- Shipping, refund, privacy, and terms pages

### Customer shopping
- Shopping cart: add, update, remove, and clear items
- Authenticated customer dashboard and order history
- Checkout flow
- Customer address management
- Individual order details

### Administration
- Admin dashboard
- User management
- Farmer management
- Product categories and product management
- Stock addition
- Order listing, details, and status updates
- Wholesale content management

### Wholesale
- Separate authenticated wholesale area protected by wholesale middleware.

## Technology Stack

- **Backend:** PHP 8.2+, Laravel 12
- **Frontend:** Blade, Vite, Tailwind CSS, Alpine.js
- **Database:** Laravel-supported database configured through environment variables
- **Authentication:** Laravel authentication scaffolding
- **Testing:** PHPUnit

## Requirements

- PHP 8.2 or newer
- Composer
- Node.js and npm
- A database supported by your Laravel configuration

## Local Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/avinash529/spice-basket.git
   cd spice-basket
   ```

2. Install PHP dependencies:

   ```bash
   composer install
   ```

3. Create the environment file and application key:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. Configure your database and other environment values in `.env`.

5. Run database migrations:

   ```bash
   php artisan migrate
   ```

6. Install frontend dependencies and build assets:

   ```bash
   npm install
   npm run build
   ```

7. Start the Laravel development server:

   ```bash
   php artisan serve
   ```

For frontend hot reload during development, run this in a separate terminal:

```bash
npm run dev
```

## Tests

Run the automated test suite with:

```bash
php artisan test
```

## Project Notes

- Do not commit your `.env` file or production credentials.
- Configure mail, database, and any external services in your local environment before using the related features.
- The application routes are organized in `routes/web.php`, with customer, wholesale, and admin areas separated by middleware.

## Author

**Avinash R**

- Portfolio: https://avinashr-portfolio.vercel.app
- GitHub: https://github.com/avinash529
