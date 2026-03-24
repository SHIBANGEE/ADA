# ADA API - Complete Backend Documentation

## Overview

This document provides complete API documentation for all ADA backend endpoints with authentication, validation, and database integration.

## Base URL
```
http://localhost:3001/api
```

## Authentication

All protected endpoints require a Bearer token in the Authorization header:

```http
Authorization: Bearer <your_jwt_token>
```

For development, use:
```http
Authorization: Bearer dev-token
```

## Database Setup

### 1. Configure Environment Variables

```env
DATABASE_URL="postgresql://username:password@localhost:5432/ada_db"
JWT_SECRET="your-super-secret-jwt-key"
```

### 2. Run Prisma Migrations

```bash
cd apps/api
pnpm db:generate
pnpm db:migrate
```

### 3. Seed Database

```bash
pnpm db:seed
# For new features specifically:
tsx src/scripts/seed-new-features.ts
```

## API Endpoints

### 🚗 Car Rentals

#### Search Car Rentals
```http
POST /api/car-rentals/search
Content-Type: application/json

{
  "pickupLocation": "JFK Airport",
  "dropoffLocation": "LAX Airport",  // optional
  "pickupDate": "2026-03-15T10:00:00Z",
  "dropoffDate": "2026-03-20T10:00:00Z",
  "carType": "suv",  // optional: economy, compact, midsize, fullsize, suv, luxury
  "driverAge": 30    // optional
}
```

**Response:**
```json
{
  "success": true,
  "count": 15,
  "rentals": [
    {
      "id": "car_123",
      "provider": "Hertz",
      "carType": "suv",
      "brand": "Jeep",
      "model": "Grand Cherokee",
      "seats": 7,
      "transmission": "automatic",
      "fuelType": "diesel",
      "pricePerDay": 85,
      "totalPrice": 425,
      "currency": "USD",
      "pickupLocation": "JFK Airport",
      "dropoffLocation": "LAX Airport",
      "features": ["4WD", "GPS", "Bluetooth"],
      "insurance": {
        "basic": 15,
        "comprehensive": 30
      }
    }
  ]
}
```

#### Book Car Rental
```http
POST /api/car-rentals/book
Authorization: Bearer <token>
Content-Type: application/json

{
  "rentalId": "car_123",
  "driverInfo": {
    "name": "John Doe",
    "licenseNumber": "D1234567",
    "email": "john@example.com",
    "phone": "+1234567890"
  },
  "insuranceType": "COMPREHENSIVE",  // optional: BASIC, COMPREHENSIVE, NONE
  "specialRequests": "Need GPS"      // optional
}
```

**Response:**
```json
{
  "success": true,
  "booking": {
    "rentalId": "car_123",
    "confirmationNumber": "CAR1707298765ABC",
    "status": "confirmed",
    "pickupDate": "2026-03-15T10:00:00Z",
    "dropoffDate": "2026-03-20T10:00:00Z",
    "totalCost": 575,
    "driverInfo": {
      "name": "John Doe",
      "licenseNumber": "D1234567",
      "email": "john@example.com"
    }
  }
}
```

#### Get Booking Details
```http
GET /api/car-rentals/booking/:confirmationNumber
Authorization: Bearer <token>
```

#### Cancel Booking
```http
DELETE /api/car-rentals/booking/:confirmationNumber
Authorization: Bearer <token>
```

---

### 🎭 Activities & Tours

#### Get Categories
```http
GET /api/activities/categories
```

#### Search Activities
```http
POST /api/activities/search
Content-Type: application/json

{
  "destination": "Paris",
  "startDate": "2026-04-01",      // optional
  "endDate": "2026-04-07",        // optional
  "category": "Tours & Sightseeing",  // optional
  "minPrice": 50,                 // optional
  "maxPrice": 200                 // optional
}
```

**Response:**
```json
{
  "success": true,
  "count": 12,
  "activities": [
    {
      "id": "act_456",
      "name": "Paris City Walking Tour",
      "provider": "Viator",
      "category": "Tours & Sightseeing",
      "description": "Explore historic Paris with a local guide",
      "duration": "3 hours",
      "price": 45,
      "currency": "USD",
      "rating": 4.8,
      "reviewCount": 234,
      "location": "Paris",
      "includes": ["Professional guide", "Entry tickets"],
      "languages": ["English", "French", "Spanish"],
      "cancellationPolicy": "Free cancellation up to 24 hours before",
      "availability": [
        { "date": "2026-04-01", "slots": 15 },
        { "date": "2026-04-02", "slots": 12 }
      ]
    }
  ]
}
```

#### Book Activity
```http
POST /api/activities/book
Authorization: Bearer <token>
Content-Type: application/json

{
  "activityId": "act_456",
  "date": "2026-04-01T09:00:00Z",
  "participants": 2,
  "customerInfo": {
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "+1234567890"
  },
  "specialRequests": "Vegetarian meal"  // optional
}
```

---

### 💰 Budget Tracking

#### Create Budget
```http
POST /api/budget
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Europe Trip 2026",
  "totalBudget": 5000,
  "currency": "USD",
  "tripId": "trip_789",           // optional
  "startDate": "2026-05-01",      // optional
  "endDate": "2026-05-15",        // optional
  "categoryAllocations": {
    "Flights": 2000,
    "Accommodation": 1500,
    "Food & Dining": 800,
    "Activities": 500,
    "Other": 200
  }
}
```

**Response:**
```json
{
  "success": true,
  "budget": {
    "id": "budget_123",
    "userId": "user_456",
    "tripId": "trip_789",
    "totalBudget": 5000,
    "currency": "USD",
    "categories": [
      {
        "category": "Flights",
        "allocated": 2000,
        "spent": 0,
        "remaining": 2000
      }
    ],
    "expenses": [],
    "alerts": []
  }
}
```

#### Get User's Budgets
```http
GET /api/budget
Authorization: Bearer <token>
```

#### Get Budget Summary
```http
GET /api/budget/:budgetId/summary
Authorization: Bearer <token>
```

**Response:**
```json
{
  "success": true,
  "summary": {
    "totalBudget": 5000,
    "totalSpent": 2845.50,
    "remaining": 2154.50,
    "percentageUsed": 56.91,
    "categoryBreakdown": [
      {
        "category": "Flights",
        "allocated": 2000,
        "spent": 1950,
        "remaining": 50
      },
      {
        "category": "Food & Dining",
        "allocated": 800,
        "spent": 650.50,
        "remaining": 149.50
      }
    ],
    "alerts": [
      {
        "id": "alert_1",
        "type": "critical",
        "message": "You've spent 97% of your Flights budget",
        "category": "Flights",
        "timestamp": "2026-02-07T10:30:00Z"
      }
    ]
  }
}
```

#### Add Expense
```http
POST /api/budget/:budgetId/expenses
Authorization: Bearer <token>
Content-Type: application/json

{
  "category": "Food & Dining",
  "amount": 45.50,
  "currency": "USD",
  "description": "Dinner at Italian restaurant",
  "type": "FOOD",  // FLIGHT, HOTEL, FOOD, TRANSPORT, ACTIVITY, OTHER
  "date": "2026-02-07T19:30:00Z",
  "paymentMethod": "Credit Card",   // optional
  "merchant": "La Trattoria",       // optional
  "receiptUrl": "https://...",      // optional
  "notes": "Great pasta!"           // optional
}
```

#### Get Expenses
```http
GET /api/budget/:budgetId/expenses?category=Food
Authorization: Bearer <token>
```

#### Delete Expense
```http
DELETE /api/budget/:budgetId/expenses/:expenseId
Authorization: Bearer <token>
```

#### Export Budget
```http
GET /api/budget/:budgetId/export?format=json
Authorization: Bearer <token>
```
Format options: `json`, `csv`, `pdf`

---

### 💱 Currency Conversion

#### Get Exchange Rates
```http
GET /api/currency/rates/USD
```

**Response:**
```json
{
  "success": true,
  "rates": {
    "base": "USD",
    "rates": {
      "EUR": 0.92,
      "GBP": 0.79,
      "JPY": 149.50
    },
    "timestamp": 1707298765000
  }
}
```

#### Convert Currency
```http
POST /api/currency/convert
Content-Type: application/json

{
  "amount": 100,
  "from": "USD",
  "to": "EUR"
}
```

**Response:**
```json
{
  "success": true,
  "conversion": {
    "from": "USD",
    "to": "EUR",
    "amount": 100,
    "converted": 92.00,
    "rate": 0.92,
    "timestamp": "2026-02-07T10:00:00Z"
  }
}
```

#### Convert to Multiple Currencies
```http
POST /api/currency/convert-multiple
Content-Type: application/json

{
  "amount": 1000,
  "from": "USD",
  "to": ["EUR", "GBP", "JPY", "AUD"]
}
```

#### Get Supported Currencies
```http
GET /api/currency/supported
```

#### Get Currency Symbol
```http
GET /api/currency/symbol/USD
```

---

### 🛡️ Travel Insurance

#### Get Insurance Quotes
```http
POST /api/insurance/quotes
Content-Type: application/json

{
  "destination": "Europe",
  "startDate": "2026-05-01",
  "endDate": "2026-05-15",
  "travelers": 2,
  "tripCost": 3000,
  "travelerAge": 35
}
```

**Response:**
```json
{
  "success": true,
  "count": 15,
  "quotes": [
    {
      "id": "quote_123",
      "provider": "World Nomads",
      "planName": "Standard Plan",
      "coverage": {
        "medical": 100000,
        "tripCancellation": 5000,
        "baggage": 2000,
        "emergencyEvacuation": 200000,
        "accidentalDeath": 25000
      },
      "price": 150,
      "currency": "USD",
      "duration": 14,
      "features": ["24/7 Emergency", "Medical Coverage"],
      "exclusions": ["Pre-existing conditions"]
    }
  ]
}
```

#### Apply for Insurance
```http
POST /api/insurance/apply
Authorization: Bearer <token>
Content-Type: application/json

{
  "quoteId": "quote_123",
  "travelerInfo": {
    "name": "John Doe",
    "dateOfBirth": "1990-01-15",
    "email": "john@example.com",
    "phone": "+1234567890",
    "address": "123 Main St, City, Country"
  },
  "tripDetails": {
    "destination": "Europe",
    "startDate": "2026-05-01",
    "endDate": "2026-05-15",
    "tripCost": 3000
  },
  "medicalHistory": {              // optional
    "preExistingConditions": ["diabetes"],
    "medications": ["insulin"]
  }
}
```

#### File Insurance Claim
```http
POST /api/insurance/claim
Authorization: Bearer <token>
Content-Type: application/json

{
  "policyNumber": "POL1707298765ABC",
  "claimType": "Medical Emergency",
  "amount": 5000,
  "description": "Hospital treatment for broken leg",
  "incidentDate": "2026-05-10",
  "documents": [
    "https://example.com/receipt1.pdf",
    "https://example.com/medical-report.pdf"
  ]
}
```

---

### 📱 Social Sharing

#### Share Content
```http
POST /api/share
Authorization: Bearer <token>
Content-Type: application/json

{
  "platform": "facebook",  // facebook, twitter, instagram, whatsapp, email
  "content": {
    "type": "itinerary",
    "title": "My Amazing Europe Trip",
    "description": "2 weeks exploring Paris, Rome, and Barcelona",
    "url": "https://yourdomain.com/share/itinerary/123",
    "imageUrl": "https://example.com/trip-photo.jpg",
    "hashtags": ["travel", "europe", "adventure"]
  },
  "recipientEmail": "friend@example.com"  // for email platform
}
```

#### Share to Multiple Platforms
```http
POST /api/share/multiple
Authorization: Bearer <token>
Content-Type: application/json

{
  "platforms": ["facebook", "twitter", "whatsapp"],
  "content": {
    "type": "activity",
    "title": "Just booked a hot air balloon ride!",
    "description": "Can't wait for this adventure!",
    "url": "https://yourdomain.com/share/activity/456"
  }
}
```

#### Generate Shareable Link
```http
POST /api/share/link
Authorization: Bearer <token>
Content-Type: application/json

{
  "contentType": "itinerary",
  "contentId": "itin_789"
}
```

---

### 🌍 Multi-Language Support (i18n)

#### Get Supported Languages
```http
GET /api/i18n/languages
```

**Response:**
```json
{
  "success": true,
  "languages": [
    { "code": "en", "name": "English", "nativeName": "English" },
    { "code": "es", "name": "Spanish", "nativeName": "Español" },
    { "code": "fr", "name": "French", "nativeName": "Français" },
    { "code": "de", "name": "German", "nativeName": "Deutsch" },
    { "code": "ja", "name": "Japanese", "nativeName": "日本語" },
    { "code": "zh", "name": "Chinese", "nativeName": "中文" }
  ]
}
```

#### Get Translations
```http
GET /api/i18n/translations/es
```

#### Translate Key
```http
POST /api/i18n/translate
Content-Type: application/json

{
  "key": "common.search",
  "language": "fr"
}
```

#### Translate Multiple Keys
```http
POST /api/i18n/translate-multiple
Content-Type: application/json

{
  "keys": ["common.search", "flight.departure", "hotel.checkIn"],
  "language": "es"
}
```

#### Auto-Detect Language
```http
POST /api/i18n/detect
Content-Type: application/json

{
  "text": "Bonjour, comment allez-vous?"
}
```

---

## Error Handling

All endpoints return errors in this format:

```json
{
  "error": "Validation failed",
  "details": [
    {
      "field": "email",
      "message": "Valid email required"
    }
  ]
}
```

### Common HTTP Status Codes

- `200` - Success
- `201` - Created
- `400` - Bad Request (validation error)
- `401` - Unauthorized (missing or invalid token)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `500` - Internal Server Error

---

## Validation

All inputs are validated using Zod schemas. See [validators/index.ts](../src/validators/index.ts) for full schemas.

---

## Database Models

See [schema.prisma](../prisma/schema.prisma) for complete database schema including:

- CarRental, CarRentalBooking
- Activity, ActivityBooking, ActivityAvailability
- Budget, BudgetCategory, Expense, BudgetAlert
- InsuranceQuote, InsurancePolicy, InsuranceClaim
- ExchangeRate, CurrencyConversion
- SharedContent, ShareAnalytics
- Translation

---

## Testing

Use the provided Postman collection or create requests with curl:

```bash
# Get car rentals
curl -X POST http://localhost:3001/api/car-rentals/search \
  -H "Content-Type: application/json" \
  -d '{"pickupLocation":"JFK Airport","pickupDate":"2026-03-15","dropoffDate":"2026-03-20"}'

# Create budget (with auth)
curl -X POST http://localhost:3001/api/budget \
  -H "Authorization: Bearer dev-token" \
  -H "Content-Type: application/json" \
  -d '{"name":"My Trip","totalBudget":5000,"currency":"USD"}'
```

---

## Development Tips

1. **Use dev token for testing**: `Authorization: Bearer dev-token`
2. **Check logs**: Logs are written to console with Pino
3. **Database changes**: Run `pnpm db:generate` after schema updates
4. **Seed data**: Run `tsx src/scripts/seed-new-features.ts`

---

## Production Checklist

- [ ] Replace dev-token with real JWT implementation
- [ ] Configure proper CORS origins
- [ ] Set up rate limiting
- [ ] Add request logging
- [ ] Implement proper error tracking (Sentry)
- [ ] Set up database backups
- [ ] Add API versioning
- [ ] Implement caching (Redis)
- [ ] Add comprehensive tests
- [ ] Set up CI/CD pipeline

---

## Support

For issues or questions, please check:
- [NEW_FEATURES.md](../../NEW_FEATURES.md)
- [README.md](../../README.md)
