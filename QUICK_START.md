# 🚀 ADA - QUICK START GUIDE

## Prerequisites Check

```powershell
# Check Docker
docker --version
docker-compose --version

# Check Node.js (should be 18+)
node --version

# Check Python (should be 3.11+)
python --version
```

## Step 1: Environment Setup (5 minutes)

```powershell
# Navigate to project
cd C:\Users\ADMIN\Desktop\ADA\ADA

# Copy environment template
Copy-Item .env.example .env

# IMPORTANT: Edit .env file with your credentials
notepad .env

# Required values to set:
# - GOOGLE_CLIENT_ID (get from https://console.cloud.google.com/)
# - GOOGLE_CLIENT_SECRET
# - MICROSOFT_CLIENT_ID (get from https://portal.azure.com/)
# - MICROSOFT_CLIENT_SECRET
# - GEMINI_API_KEY (get from https://makersuite.google.com/app/apikey)
# - JWT_SECRET (generate random string: openssl rand -hex 32)
```

## Step 2: Build Services (10-15 minutes)

```powershell
# Build all Docker images
docker-compose build

# This will build:
# - PostgreSQL database
# - Redis cache
# - RabbitMQ message broker
# - 6 Python microservices
# - Node.js API gateway
# - Next.js frontend
```

## Step 3: Start Infrastructure (2 minutes)

```powershell
# Start databases first
docker-compose up -d postgres redis rabbitmq

# Wait 30 seconds for health checks
Start-Sleep -Seconds 30

# Verify they're healthy
docker-compose ps
```

## Step 4: Start Microservices (2 minutes)

```powershell
# Start all Python services
docker-compose up -d event-detection nlp-extraction prediction optimization state-machine auth

# Check logs
docker-compose logs -f event-detection
# Press Ctrl+C to stop watching logs
```

## Step 5: Start Frontend & API (2 minutes)

```powershell
# Start Node.js API gateway and Next.js web
docker-compose up -d api web

# View all running services
docker-compose ps
```

## Step 6: Access the System

### Main Applications
- **Web App**: http://localhost:3000
- **API Gateway**: http://localhost:3001

### Microservices (with Swagger docs)
- **Event Detection**: http://localhost:8001/docs
- **NLP Extraction**: http://localhost:8002/docs
- **LSTM Prediction**: http://localhost:8003/docs
- **NSGA-II Optimization**: http://localhost:8004/docs
- **State Machine**: http://localhost:8005/docs
- **Auth Service**: http://localhost:8006/docs

### Infrastructure
- **RabbitMQ Dashboard**: http://localhost:15672 (guest/guest)
- **PostgreSQL**: localhost:5432 (ada_user/ada_password)
- **Redis**: localhost:6379

## Step 7: Test the System

### Option A: Use Swagger UI
```
1. Go to http://localhost:8006/docs (Auth Service)
2. Try POST /auth/register
3. Register a test user
4. Get JWT token
5. Test other services with the token
```

### Option B: Use cURL
```powershell
# Register user
curl -X POST http://localhost:8006/auth/register `
  -H "Content-Type: application/json" `
  -d '{\"email\":\"test@example.com\",\"password\":\"password123\",\"name\":\"Test User\"}'

# The response will include a JWT token
# Copy the token and use it in subsequent requests

# Create itinerary
curl -X POST http://localhost:8005/itinerary/create `
  -H "Content-Type: application/json" `
  -H "Authorization: Bearer YOUR_JWT_TOKEN" `
  -d '{\"user_id\":\"user_id_from_registration\",\"title\":\"Trip to Goa\",\"destination\":\"Goa\"}'
```

### Option C: Test Event Detection
```powershell
# This requires OAuth tokens - see OAuth setup below
curl -X POST "http://localhost:8001/detect/gmail?user_id=test_user&access_token=YOUR_GMAIL_TOKEN"
```

## Step 8: Train LSTM Model (Optional)

```powershell
# Train the preference prediction model
docker-compose exec prediction python -c "
import asyncio
from lstm_model import LSTMPreferenceModel

async def train():
    model = LSTMPreferenceModel()
    await model.load_or_initialize()
    metrics = await model.train(epochs=50)
    print(f'Training complete: {metrics}')

asyncio.run(train())
"
```

## Troubleshooting

### Services won't start
```powershell
# Check logs
docker-compose logs [service-name]

# Restart specific service
docker-compose restart [service-name]

# Rebuild if needed
docker-compose build --no-cache [service-name]
docker-compose up -d [service-name]
```

### Database issues
```powershell
# Reset database
docker-compose down -v
docker-compose up -d postgres
Start-Sleep -Seconds 10
docker-compose up -d
```

### Port conflicts
```powershell
# Check what's using a port
netstat -ano | findstr :8001

# Kill process by PID
taskkill /PID [PID] /F
```

### Python module errors
```powershell
# Download SpaCy model (if needed)
docker-compose exec nlp-extraction python -m spacy download en_core_web_sm

# Rebuild service
docker-compose build nlp-extraction
docker-compose up -d nlp-extraction
```

## OAuth Setup (For Email Detection)

### Google OAuth
1. Go to https://console.cloud.google.com/
2. Create new project "ADA"
3. Enable Gmail API
4. Create OAuth 2.0 credentials
5. Add redirect URI: `http://localhost:3000/auth/callback`
6. Copy Client ID and Secret to `.env`

### Microsoft OAuth
1. Go to https://portal.azure.com/
2. Register new application "ADA"
3. Add redirect URI: `http://localhost:3000/auth/callback`
4. Add Microsoft Graph API permissions:
   - Mail.Read
   - Calendars.Read
5. Copy Application ID and Secret to `.env`

### Gemini API
1. Go to https://makersuite.google.com/app/apikey
2. Create new API key
3. Copy to `.env` as `GEMINI_API_KEY`

## Development Workflow

### View all logs
```powershell
docker-compose logs -f
```

### View specific service logs
```powershell
docker-compose logs -f event-detection
```

### Restart a service after code changes
```powershell
docker-compose restart event-detection
```

### Stop all services
```powershell
docker-compose down
```

### Stop and remove all data
```powershell
docker-compose down -v
```

## Health Check Commands

```powershell
# Check all services
docker-compose ps

# Check specific service health
curl http://localhost:8001/health
curl http://localhost:8002/health
curl http://localhost:8003/health
curl http://localhost:8004/health
curl http://localhost:8005/health
curl http://localhost:8006/health
```

## Performance Testing

```powershell
# Test Event Detection latency
Measure-Command { 
  curl http://localhost:8001/health 
}

# Test NLP Extraction
Measure-Command {
  curl -X POST http://localhost:8002/extract/entities `
    -H "Content-Type: application/json" `
    -d '{\"text\":\"Flight booking confirmed for IndiGo 6E-123 on March 15, 2026\"}'
}

# Test LSTM Prediction
Measure-Command {
  curl -X POST http://localhost:8003/predict/preferences?user_id=test_user
}

# Test NSGA-II Optimization
Measure-Command {
  curl -X POST http://localhost:8004/optimize/itinerary `
    -H "Content-Type: application/json" `
    -d '{\"user_id\":\"test\",\"destination\":\"Goa\",\"start_date\":\"2026-03-15\",\"end_date\":\"2026-03-20\"}'
}
```

## Next Steps

1. ✅ System is running
2. → Test authentication flow
3. → Create test user
4. → Detect sample events
5. → Run optimization
6. → Explore Swagger docs for each service
7. → Read full documentation in README_MICROSERVICES.md
8. → Review PROJECT_REBUILD_SUMMARY.md for architecture details

## Need Help?

- **Documentation**: See README_MICROSERVICES.md
- **Architecture**: See PROJECT_REBUILD_SUMMARY.md
- **API Reference**: Visit http://localhost:8001/docs (and other service docs)
- **Logs**: `docker-compose logs -f [service-name]`

---

**🎉 Congratulations! ADA is now running!**
