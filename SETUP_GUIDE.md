# Setup Guide

Complete setup instructions for the Advanced Billing System.

## Requirements

- Node.js 18+ (LTS version recommended)
- npm, yarn, or pnpm
- Git (for cloning)

## Installation Steps

### 1. Clone or Download

If you have a Git repository:
```bash
git clone <repository-url>
cd advanced-billing-system
```

Or download and extract the ZIP file, then navigate to the folder.

### 2. Install Dependencies

Using npm:
```bash
npm install
```

Using yarn:
```bash
yarn install
```

Using pnpm:
```bash
pnpm install
```

### 3. Database Setup

#### Using SQLite (Default - No configuration needed)

The default setup uses SQLite, which requires no additional configuration:

```bash
npx prisma generate
npx prisma db push
```

#### Using PostgreSQL

1. Create a PostgreSQL database
2. Create a `.env` file in the root directory:
   ```env
   DATABASE_URL="postgresql://user:password@localhost:5432/billing_db"
   ```
3. Update `prisma/schema.prisma`:
   ```prisma
   datasource db {
     provider = "postgresql"
     url      = env("DATABASE_URL")
   }
   ```
4. Generate and migrate:
   ```bash
   npx prisma generate
   npx prisma migrate dev --name init
   ```

#### Using MySQL

1. Create a MySQL database
2. Create a `.env` file:
   ```env
   DATABASE_URL="mysql://user:password@localhost:3306/billing_db"
   ```
3. Update `prisma/schema.prisma`:
   ```prisma
   datasource db {
     provider = "mysql"
     url      = env("DATABASE_URL")
   }
   ```
4. Generate and migrate:
   ```bash
   npx prisma generate
   npx prisma migrate dev --name init
   ```

### 4. Environment Variables (Optional)

Create a `.env` file in the root directory if needed:

```env
# Database (required only if not using SQLite)
DATABASE_URL="your-database-url"

# Next.js (optional)
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

### 5. Run Development Server

```bash
npm run dev
```

Or:
```bash
yarn dev
```

Or:
```bash
pnpm dev
```

### 6. Open in Browser

Navigate to [http://localhost:3000](http://localhost:3000)

## Verification

To verify everything is working:

1. Check if the server starts without errors
2. Open the browser and see the dashboard
3. Try creating a product
4. Try creating a customer
5. Try creating an invoice

## Troubleshooting

### Database Connection Errors

- Check if your database is running
- Verify DATABASE_URL in .env file
- Ensure database credentials are correct

### Prisma Errors

```bash
# Regenerate Prisma client
npx prisma generate

# Reset database (SQLite only)
rm prisma/dev.db
npx prisma db push
```

### Port Already in Use

If port 3000 is already in use:

1. Kill the process using port 3000:
   ```bash
   # On Mac/Linux
   lsof -ti:3000 | xargs kill
   
   # On Windows
   netstat -ano | findstr :3000
   taskkill /PID <PID> /F
   ```
2. Or change the port:
   ```bash
   PORT=3001 npm run dev
   ```

### Build Errors

```bash
# Clear Next.js cache
rm -rf .next

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

## Production Build

To create a production build:

```bash
npm run build
npm start
```

## Database Management

### View Database (Prisma Studio)

```bash
npx prisma studio
```

Opens a GUI to view and edit database records.

### Create Migration

```bash
npx prisma migrate dev --name migration-name
```

### Reset Database (Development)

⚠️ **Warning**: This will delete all data!

```bash
npx prisma migrate reset
```

## Additional Tools

### Linting

```bash
npm run lint
```

### Type Checking

```bash
npx tsc --noEmit
```

## Next Steps

After successful setup:

1. Read the [Quick Start Guide](./QUICK_START.md)
2. Add your first products
3. Add your customers
4. Create invoices
5. Explore reports

## Support

For issues:
1. Check the troubleshooting section above
2. Review the main README.md
3. Check GitHub Issues
4. Create a new issue if needed

---

Happy coding! 🚀
