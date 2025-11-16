# Quick Start Guide

Get your billing system up and running in minutes!

## Step 1: Install Dependencies

```bash
npm install
```

## Step 2: Initialize Database

```bash
npx prisma generate
npx prisma db push
```

This will:
- Generate Prisma client
- Create SQLite database (default)
- Set up all tables

## Step 3: Start Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Step 4: Get Started

### Add Your First Product

1. Click **Products** in the navigation
2. Click **Add Product**
3. Fill in:
   - Name: "Example Product"
   - SKU: "PROD-001"
   - Price: 1000
   - Tax Rate: 18% (for GST invoices)
   - Stock: 100
   - Click **Create**

### Add Your First Customer

1. Click **Customers** in the navigation
2. Click **Add Customer**
3. Fill in:
   - Name: "Example Customer"
   - Email: "customer@example.com"
   - Phone: "+91 1234567890"
   - For GST customer: Add GSTIN (e.g., "29ABCDE1234F1Z5")
   - Click **Create**

### Create Your First Invoice

1. Click **Create Invoice** in the navigation
2. Select **Invoice Type**: GST or Non-GST
3. Choose a customer
4. Click **Add Item**
5. Select a product, enter quantity
6. Review totals
7. Click **Create Invoice**

### Download Invoice PDF

1. Go to **Invoices** page
2. Click **PDF** button on any invoice
3. Invoice will download as PDF

### View Reports

1. Click **Reports** in the navigation
2. View dashboard with:
   - Total revenue
   - Invoice statistics
   - Top products
   - Revenue by date
3. Use date filters for specific periods

## Tips

- **GST Invoices**: Select GST invoice type and ensure customer has GSTIN
- **Non-GST Invoices**: Select Non-GST invoice type, tax rates will be ignored
- **Discounts**: Add item-level or invoice-level discounts (amount or percentage)
- **Stock Management**: Stock is automatically deducted when creating invoices
- **Invoice Status**: Update invoice status from the invoice detail page

## Next Steps

- Customize your business settings
- Add more products and customers
- Create invoices for your business
- Explore reports and analytics
- Customize invoice templates (optional)

## Need Help?

Check the main README.md for detailed documentation and troubleshooting.

Happy billing! 🎉
