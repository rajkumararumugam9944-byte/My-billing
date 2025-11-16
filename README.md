# Advanced Billing System

A comprehensive, modern billing system with GST and non-GST invoice support, product management, customer management, and advanced reporting features. Built with Next.js, TypeScript, Prisma, and Tailwind CSS.

## Features

### Core Features
- ✅ **Dual Invoice Types**: Support for both GST and non-GST invoices
- ✅ **Product Management**: Complete CRUD operations for products with SKU, pricing, tax rates, and inventory tracking
- ✅ **Customer Management**: Manage customers with GSTIN, PAN, and full address details
- ✅ **Invoice Generation**: Create, edit, and manage invoices with automatic calculations
- ✅ **PDF Export**: Download invoices as PDF files

### Advanced Features
- ✅ **Dashboard Analytics**: Real-time statistics and insights
- ✅ **Reports & Analytics**: Comprehensive reporting with date filters
- ✅ **Top Products Analysis**: Track best-selling products
- ✅ **Revenue Tracking**: Daily revenue breakdown
- ✅ **Tax Calculations**: Automatic GST calculation for GST invoices
- ✅ **Discount Management**: Support for both amount and percentage-based discounts at item and invoice levels
- ✅ **Invoice Status Tracking**: Track invoice status (Pending, Paid, Overdue, Cancelled)
- ✅ **Stock Management**: Automatic stock deduction on invoice creation

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Database**: SQLite (via Prisma) - easily switchable to PostgreSQL, MySQL, etc.
- **ORM**: Prisma
- **Styling**: Tailwind CSS
- **PDF Generation**: jsPDF
- **UI Components**: Custom components with Radix UI

## Prerequisites

- Node.js 18+ 
- npm or yarn or pnpm

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd advanced-billing-system
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Set up the database**
   ```bash
   npx prisma generate
   npx prisma db push
   ```

4. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   ```

5. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## Database Setup

The application uses Prisma with SQLite by default. To use a different database:

1. Update `prisma/schema.prisma`:
   ```prisma
   datasource db {
     provider = "postgresql" // or "mysql" or "sqlite"
     url      = env("DATABASE_URL")
   }
   ```

2. Create a `.env` file:
   ```env
   DATABASE_URL="your-database-connection-string"
   ```

3. Run migrations:
   ```bash
   npx prisma migrate dev
   ```

## Project Structure

```
advanced-billing-system/
├── app/
│   ├── api/              # API routes
│   │   ├── products/     # Product endpoints
│   │   ├── customers/    # Customer endpoints
│   │   ├── invoices/     # Invoice endpoints
│   │   └── reports/      # Report endpoints
│   ├── products/         # Products page
│   ├── customers/        # Customers page
│   ├── invoices/         # Invoices listing & detail pages
│   ├── create-invoice/   # Invoice creation page
│   ├── reports/          # Reports & analytics page
│   ├── layout.tsx        # Root layout
│   ├── page.tsx          # Dashboard/home page
│   └── globals.css       # Global styles
├── components/           # Reusable components
│   └── Navbar.tsx        # Navigation component
├── lib/                  # Utility functions
│   ├── prisma.ts         # Prisma client
│   └── utils.ts          # Helper functions
├── prisma/               # Database schema
│   └── schema.prisma     # Prisma schema definition
└── public/               # Static assets
```

## Usage

### Creating Products
1. Navigate to **Products** from the main menu
2. Click **Add Product**
3. Fill in product details:
   - Name, SKU, Description
   - Price and Tax Rate (for GST invoices)
   - Stock quantity and unit
   - Category (optional)

### Managing Customers
1. Navigate to **Customers** from the main menu
2. Click **Add Customer**
3. Fill in customer information:
   - Name, Email, Phone
   - Address details
   - GSTIN (for GST customers)
   - PAN number (optional)

### Creating Invoices

#### GST Invoice
1. Navigate to **Create Invoice**
2. Select **Invoice Type**: GST
3. Choose a customer (customer should have GSTIN for GST invoices)
4. Add products to the invoice
5. Products will automatically apply their tax rates
6. Add discounts if needed (item-level or invoice-level)
7. Review totals and submit

#### Non-GST Invoice
1. Navigate to **Create Invoice**
2. Select **Invoice Type**: Non-GST
3. Choose a customer
4. Add products (tax rates will be ignored)
5. Add discounts if needed
6. Review totals and submit

### Viewing Reports
1. Navigate to **Reports** from the main menu
2. View comprehensive analytics:
   - Total revenue and invoice statistics
   - Top selling products
   - Revenue by date
   - GST vs Non-GST invoice breakdown
3. Use date filters to view reports for specific periods

### Downloading Invoices
1. Navigate to **Invoices** to view all invoices
2. Click **PDF** button on any invoice to download
3. Or view invoice details and download from there

## API Endpoints

### Products
- `GET /api/products` - Get all products
- `POST /api/products` - Create product
- `GET /api/products/[id]` - Get product by ID
- `PUT /api/products/[id]` - Update product
- `DELETE /api/products/[id]` - Delete product

### Customers
- `GET /api/customers` - Get all customers
- `POST /api/customers` - Create customer
- `GET /api/customers/[id]` - Get customer by ID
- `PUT /api/customers/[id]` - Update customer
- `DELETE /api/customers/[id]` - Delete customer

### Invoices
- `GET /api/invoices` - Get all invoices
- `POST /api/invoices` - Create invoice
- `GET /api/invoices/[id]` - Get invoice by ID
- `PUT /api/invoices/[id]` - Update invoice
- `DELETE /api/invoices/[id]` - Delete invoice
- `GET /api/invoices/[id]/pdf` - Download invoice PDF

### Reports
- `GET /api/reports` - Get report data
- Query parameters:
  - `startDate` - Filter start date
  - `endDate` - Filter end date

## Database Schema

### Product
- id, name, description, sku, price, taxRate, category, stock, unit, isActive

### Customer
- id, name, email, phone, address, city, state, pincode, gstin, pan, customerType

### Invoice
- id, invoiceNumber, customerId, invoiceDate, dueDate, invoiceType, subtotal, taxAmount, discount, total, status, notes, terms

### InvoiceItem
- id, invoiceId, productId, quantity, unitPrice, taxRate, discount, subtotal, taxAmount, total

## Customization

### Changing Currency
Edit `lib/utils.ts` in the `formatCurrency` function to change the currency format.

### Adding Tax Rates
Tax rates are configured per product. You can also set default tax rates in the product creation form.

### Invoice Numbering
Customize invoice numbering in `lib/utils.ts` - `generateInvoiceNumber()` function.

## Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Import project to Vercel
3. Add environment variables if needed
4. Deploy

### Other Platforms
The application can be deployed to any platform that supports Next.js:
- Netlify
- AWS Amplify
- DigitalOcean App Platform
- Self-hosted with Node.js

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

For issues and feature requests, please use the GitHub Issues section.

## Roadmap

- [ ] Multi-currency support
- [ ] Email invoice delivery
- [ ] Payment tracking and reconciliation
- [ ] Recurring invoices
- [ ] Advanced inventory management
- [ ] Multi-user support with roles
- [ ] Mobile app (React Native)
- [ ] Integration with accounting software
- [ ] Barcode/QR code support
- [ ] Export to Excel/CSV

## Acknowledgments

- Next.js team for the amazing framework
- Prisma for the excellent ORM
- Tailwind CSS for the utility-first CSS framework
- jsPDF for PDF generation capabilities

---

Built with ❤️ using Next.js and TypeScript
