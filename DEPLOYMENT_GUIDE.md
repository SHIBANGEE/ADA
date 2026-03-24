# Backend Deployment & Setup Guide

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ and pnpm installed
- PostgreSQL database (local or cloud)
- Git for version control

### 1. Environment Setup

Create `.env` file in `apps/api/`:

```env
# Database
DATABASE_URL="postgresql://username:password@localhost:5432/ada_travel?schema=public"

# JWT Authentication
JWT_SECRET="your-super-secret-jwt-key-change-in-production"
JWT_EXPIRES_IN="7d"

# API Configuration
PORT=3001
NODE_ENV="development"

# Feature Flags
ENABLE_DEV_AUTH=true  # Allows "dev-token" for development

# Third-party API Keys (for production)
EXCHANGE_RATE_API_KEY=""
GETYOURGUIDE_API_KEY=""
VIATOR_API_KEY=""
```

### 2. Database Setup

```bash
# Navigate to API directory
cd apps/api

# Generate Prisma client
pnpm db:generate

# Push schema to database
pnpm db:migrate

# Seed initial data
pnpm db:seed

# Seed new features data (car rentals, activities, etc.)
pnpm db:seed:new

# Open Prisma Studio to view data (optional)
pnpm db:studio
```

### 3. Install Dependencies

```bash
# From root directory
pnpm install
```

### 4. Start Development Server

```bash
# From root or apps/api directory
pnpm dev
```

Server will start on `http://localhost:3001`

## 📚 Database Schema

### Core Models

#### User & Authentication
- `User` - User accounts with email/password
- `AuthAccount` - OAuth accounts (Google, Facebook, etc.)

#### Car Rentals
- `CarRental` - Available rental vehicles
- `CarRentalBooking` - User bookings

#### Activities
- `Activity` - Tours, experiences, attractions
- `ActivityBooking` - User bookings
- `ActivityAvailability` - Date-based availability

#### Budget Tracking
- `Budget` - Trip budgets
- `BudgetCategory` - Categories (accommodation, food, transport, etc.)
- `Expense` - Individual expenses
- `BudgetAlert` - Auto-generated alerts (75%, 90% thresholds)

#### Travel Insurance
- `InsuranceQuote` - Available insurance plans
- `InsurancePolicy` - Active user policies
- `InsuranceClaim` - Filed claims

#### Currency
- `ExchangeRate` - Cached exchange rates
- `CurrencyConversion` - User conversion history

#### Social Sharing
- `SharedContent` - Shareable itineraries/trips
- `ShareAnalytics` - View/click/share tracking

#### Translations
- `Translation` - Multi-language support

## 🔐 Authentication

### Development Mode

Use the dev token for testing:

```bash
curl -H "Authorization: Bearer dev-token" http://localhost:3001/api/budget
```

### Production JWT

```typescript
// Login to get JWT token
POST /api/auth/login
{
  "email": "user@example.com",
  "password": "password"
}

// Use token in subsequent requests
Authorization: Bearer <jwt-token>
```

## 📝 API Endpoints

### Budget Tracking

```bash
# Create budget
POST /api/budget
Authorization: Bearer dev-token
{
  "name": "Europe Trip",
  "totalBudget": 5000,
  "currency": "USD",
  "categories": [
    { "name": "Accommodation", "allocatedAmount": 2000 },
    { "name": "Food", "allocatedAmount": 1500 }
  ]
}

# Add expense
POST /api/budget/:budgetId/expense
{
  "category": "Food",
  "amount": 45.50,
  "description": "Dinner at restaurant",
  "date": "2024-01-15"
}

# Get budget with analytics
GET /api/budget/:budgetId
```

### Activities

```bash
# Search activities
POST /api/activities/search
{
  "location": "Paris",
  "category": "SIGHTSEEING",
  "date": "2024-02-01",
  "minRating": 4.5
}

# Book activity
POST /api/activities/book
Authorization: Bearer dev-token
{
  "activityId": "abc123",
  "date": "2024-02-01",
  "numberOfPeople": 2,
  "specialRequests": "Vegetarian meal"
}

# Get user bookings
GET /api/activities/user/bookings
Authorization: Bearer dev-token
```

### Car Rentals

```bash
# Search cars
POST /api/car-rentals/search
{
  "location": "Paris",
  "pickupDate": "2024-02-01",
  "dropoffDate": "2024-02-07",
  "carType": "SUV"
}

# Book car
POST /api/car-rentals/book
Authorization: Bearer dev-token
{
  "carId": "car123",
  "pickupDate": "2024-02-01",
  "pickupTime": "10:00",
  "dropoffDate": "2024-02-07",
  "dropoffTime": "18:00"
}
```

### Currency Conversion

```bash
# Get exchange rates
GET /api/currency/rates?base=USD&targets=EUR,GBP,JPY

# Convert currency
POST /api/currency/convert
{
  "amount": 100,
  "from": "USD",
  "to": "EUR"
}

# Get conversion history
GET /api/currency/history
Authorization: Bearer dev-token
```

### Travel Insurance

```bash
# Get quotes
POST /api/insurance/quotes
{
  "tripType": "INTERNATIONAL",
  "destination": "France",
  "startDate": "2024-02-01",
  "endDate": "2024-02-10",
  "travelers": 2,
  "tripCost": 3000,
  "coverageType": ["MEDICAL", "TRIP_CANCELLATION"]
}

# Apply for insurance
POST /api/insurance/apply
Authorization: Bearer dev-token
{
  "quoteId": "quote123",
  "tripDetails": {...},
  "travelers": [...],
  "emergencyContact": {...}
}

# File claim
POST /api/insurance/claim
Authorization: Bearer dev-token
{
  "policyId": "pol123",
  "claimType": "MEDICAL",
  "incidentDate": "2024-02-05",
  "description": "Emergency medical treatment",
  "claimAmount": 500,
  "documents": ["receipt1.pdf"]
}
```

### Social Sharing

```bash
# Create shareable link
POST /api/social/share
Authorization: Bearer dev-token
{
  "contentType": "ITINERARY",
  "contentId": "itinerary123",
  "title": "My Europe Trip",
  "description": "2 weeks across France and Italy"
}

# Get shared content (public)
GET /api/social/share/:token

# Track interaction
POST /api/social/track/:token
{
  "eventType": "CLICK",
  "metadata": {"platform": "twitter"}
}

# Get analytics
GET /api/social/analytics/:shareId
Authorization: Bearer dev-token
```

## 🧪 Testing

### Database Reset & Reseed

```bash
# Completely reset database with fresh seed data
pnpm db:reset
```

### Test Data

After seeding, you'll have:
- 3 car rental vehicles (Economy, SUV, Luxury)
- 3 activities (City tour, scuba diving, cooking class)
- Each activity with 30 days of availability
- 3 exchange rate pairs (USD/EUR, EUR/USD, GBP/USD)
- 2 insurance quotes (Travel Guard, World Nomads)

### Manual Testing

```bash
# Create a test budget
curl -X POST http://localhost:3001/api/budget \
  -H "Authorization: Bearer dev-token" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Budget",
    "totalBudget": 1000,
    "currency": "USD",
    "categories": [
      {"name": "Food", "allocatedAmount": 500}
    ]
  }'

# Add expense to trigger alert
curl -X POST http://localhost:3001/api/budget/<budget-id>/expense \
  -H "Authorization: Bearer dev-token" \
  -H "Content-Type: application/json" \
  -d '{
    "category": "Food",
    "amount": 400,
    "description": "Test expense"
  }'
```

## 🔧 Development Commands

```bash
# Start dev server with auto-reload
pnpm dev

# Build for production
pnpm build

# Start production server
pnpm start

# Type checking
pnpm type-check

# Linting
pnpm lint

# Format code
pnpm format

# Run tests
pnpm test

# Test coverage
pnpm test:coverage

# Clean build artifacts
pnpm clean
```

## 📦 Database Commands

```bash
# Generate Prisma client
pnpm db:generate

# Push schema changes to DB
pnpm db:migrate

# Seed core data (users, flights, hotels, etc.)
pnpm db:seed

# Seed new features data
pnpm db:seed:new

# Reset DB and reseed everything
pnpm db:reset

# Open Prisma Studio (GUI for database)
pnpm db:studio
```

## 🚢 Production Deployment

### Environment Variables

```env
DATABASE_URL="postgresql://user:pass@production-db.com:5432/ada_travel"
JWT_SECRET="your-strong-production-secret-change-this"
JWT_EXPIRES_IN="7d"
PORT=3001
NODE_ENV="production"
ENABLE_DEV_AUTH=false  # Disable dev token in production
```

### Deployment Steps

1. **Build the application**
   ```bash
   pnpm build
   ```

2. **Set up database**
   ```bash
   pnpm db:generate
   pnpm db:migrate
   pnpm db:seed
   pnpm db:seed:new
   ```

3. **Start production server**
   ```bash
   pnpm start
   ```

### Docker Deployment (Optional)

```dockerfile
FROM node:18-alpine

WORKDIR /app

# Install pnpm
RUN npm install -g pnpm

# Copy package files
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY apps/api/package.json ./apps/api/

# Install dependencies
RUN pnpm install --frozen-lockfile

# Copy source code
COPY . .

# Generate Prisma client
RUN cd apps/api && pnpm db:generate

# Build application
RUN pnpm build

EXPOSE 3001

CMD ["pnpm", "start"]
```

## 🐛 Troubleshooting

### Database Connection Issues

```bash
# Verify DATABASE_URL is correct
echo $DATABASE_URL

# Test PostgreSQL connection
psql $DATABASE_URL -c "SELECT 1"

# Regenerate Prisma client
pnpm db:generate
```

### Authentication Issues

```bash
# Verify JWT_SECRET is set
echo $JWT_SECRET

# Check if dev mode is enabled
echo $ENABLE_DEV_AUTH

# Test with dev token
curl -H "Authorization: Bearer dev-token" http://localhost:3001/api/budget
```

### Seed Data Issues

```bash
# Check if tables exist
pnpm db:studio

# Reset and reseed
pnpm db:reset

# Run individual seed scripts
pnpm db:seed
pnpm db:seed:new
```

## 📊 Monitoring

### Database Health

```bash
# Open Prisma Studio
pnpm db:studio

# Check query performance
# Look at Prisma logs in development
```

### API Health

```bash
# Check server status
curl http://localhost:3001/health

# View logs
# Check terminal output for errors
```

## 🔒 Security Checklist

- [ ] Change default JWT_SECRET
- [ ] Disable ENABLE_DEV_AUTH in production
- [ ] Use HTTPS in production
- [ ] Set up rate limiting (already implemented)
- [ ] Enable CORS for specific domains only
- [ ] Validate all user inputs (Zod schemas implemented)
- [ ] Use prepared statements (Prisma ORM does this)
- [ ] Regular dependency updates
- [ ] Database backups
- [ ] Error monitoring (Sentry, etc.)

## 📈 Performance Tips

1. **Database Indexing** - Already configured in schema.prisma
2. **Caching** - Exchange rates cached for 1 hour
3. **Pagination** - Implement for large result sets
4. **Connection Pooling** - Configured by Prisma
5. **Query Optimization** - Use Prisma's `select` and `include` carefully

## 🎯 Next Steps

1. **Testing**
   - Write unit tests for services
   - Integration tests for API endpoints
   - E2E tests for critical flows

2. **Documentation**
   - Generate OpenAPI/Swagger docs
   - Add JSDoc comments
   - Create Postman collection

3. **Monitoring**
   - Add APM (Application Performance Monitoring)
   - Set up error tracking (Sentry)
   - Configure logging (Winston, Pino)

4. **Scaling**
   - Implement Redis caching
   - Add queue system (Bull, BullMQ)
   - Horizontal scaling with load balancer

5. **Features**
   - Real-time notifications (WebSockets)
   - Email notifications
   - SMS alerts for important events
   - Mobile app integration

## 📞 Support

For issues or questions:
- GitHub Issues: https://github.com/shru2004/ADA/issues
- Documentation: [BACKEND_COMPLETE_API_DOCS.md](./BACKEND_COMPLETE_API_DOCS.md)

---

**Built with ❤️ using Node.js, Express, TypeScript, Prisma, and PostgreSQL**
