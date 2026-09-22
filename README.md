# AH_10

## Submission Requirement

## Team Members: 
Katrine Klapacz
email: klapa@iastate.edu
Abigail Good
email: ag8220@iastate.edu

## Project Description: 
We created a digital cookbook web application. Users can view and review public recipes. They can also manage a private cookbook with saved publc recipes and added personal recipes, as well as a shopping list. 

## Setup Instructions: 
## Prerequisites
- Node.js 18+
- MongoDB running locally on port 27017

### 1. Server
```bash
cd server
npm install
cp .env.example .env
npm run dev            # starts on http://localhost:5001
```

### 2. Seed Admin User
```bash
cd server
node scripts/seedAdmin.js
# Default: admin@cookbook.com / admin123456
```

### 3. Client

```bash
cd client
npm install
npm run dev            # starts on http://localhost:5173
```

