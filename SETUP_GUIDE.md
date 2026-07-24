# 🚀 ROYAL Hotels - MongoDB, Payments, Auth & Email Setup Guide

Complete step-by-step guide to set up MongoDB, Razorpay payments, JWT authentication, and email notifications.

---

## 📋 Table of Contents

1. [Prerequisites & Installation](#prerequisites--installation)
2. [MongoDB Setup](#mongodb-setup)
3. [Environment Configuration](#environment-configuration)
4. [Razorpay Setup](#razorpay-setup)
5. [Email Configuration](#email-configuration)
6. [Database Seeding](#database-seeding)
7. [API Testing](#api-testing)
8. [Frontend Integration](#frontend-integration)
9. [Deployment Checklist](#deployment-checklist)

---

## Prerequisites & Installation

### 1. Install MongoDB Locally (Windows)

**Option A: Using MongoDB Community Edition**

1. Download MongoDB from: https://www.mongodb.com/try/download/community
2. Run the installer and follow the setup wizard
3. Choose "Install MongoDB as a Service"
4. Default installation path: `C:\Program Files\MongoDB\Server\7.0`

**Verify Installation:**
```powershell
mongosh
# Should open MongoDB shell
db.version()  # Shows MongoDB version
exit
```

**Option B: Using Docker (Easier)**

```powershell
# Install Docker Desktop first
docker pull mongo:latest
docker run -d -p 27017:27017 --name royal-mongo mongo:latest
# MongoDB now runs on http://localhost:27017
```

### 2. Install Required Backend Packages

All packages are already installed via `npm install razorpay`, but verify:

```powershell
cd "hotel booking system\backend"
npm install
npm list mongoose bcryptjs jsonwebtoken nodemailer razorpay
```

**Expected packages:**
- ✅ mongoose (MongoDB ODM)
- ✅ bcryptjs (Password hashing)
- ✅ jsonwebtoken (JWT tokens)
- ✅ nodemailer (Email service)
- ✅ razorpay (Payment gateway)

---

## MongoDB Setup

### 1. Start MongoDB Service

**Windows (if installed as service):**
```powershell
# MongoDB should start automatically
# Verify it's running:
netstat -ano | findstr :27017
```

**Docker:**
```powershell
docker start royal-mongo
```

### 2. Test MongoDB Connection

```powershell
mongosh
use royal-hotel-booking
db.hotels.find()
exit
```

### 3. Verify Backend Connection

The backend will automatically connect when you start the server. Look for:
```
✅ MongoDB connected successfully
```

If connection fails, check:
- MongoDB is running on `localhost:27017`
- MONGODB_URI is correct in `.env`
- No firewall blocks port 27017

---

## Environment Configuration

### Update Backend .env File

**File:** `backend/.env`

```env
# Server
PORT=5000
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/royal-hotel-booking

# JWT
JWT_SECRET=your_jwt_secret_key_here_change_in_production_12345

# Email (Gmail SMTP)
SMTP_EMAIL=thecriminal9998@gmail.com
SMTP_PASSWORD=your_app_password_here

# Brand
BRAND_NAME=ROYAL Hotels
COMPANY_EMAIL=concierge@royalhotels.com
COMPANY_PHONE=+1 (888) 769-2501

# Razorpay
RAZORPAY_KEY_ID=your_razorpay_key_id_here
RAZORPAY_KEY_SECRET=your_razorpay_key_secret_here
```

### ⚠️ Important: Secure These Values!

**Never commit `.env` to GitHub!** Store sensitive values:

1. JWT_SECRET - Generate a strong random string:
   ```powershell
   [System.Convert]::ToBase64String([System.Text.Encoding]::UTF8.GetBytes((Get-Random -SetSeed 0 | Out-String).Trim())) | Select-Object -First 50
   ```

2. SMTP_PASSWORD - Gmail App Password (not your regular password!)
3. RAZORPAY_KEY_* - Get from Razorpay dashboard

---

## Razorpay Setup

### 1. Create Razorpay Account

1. Go to https://razorpay.com
2. Sign up and complete KYC verification
3. Navigate to **Settings → API Keys**
4. Copy **Key ID** and **Key Secret**

### 2. Add to .env

```env
RAZORPAY_KEY_ID=rzp_live_xxxxx
RAZORPAY_KEY_SECRET=xxxxx
```

### 3. Test Razorpay Integration

Use these test cards:

| Card | Number | CVV | Date |
|------|--------|-----|------|
| Success | 4111111111111111 | Any 3 digits | Any future date |
| Failed | 4000000000000002 | Any 3 digits | Any future date |

---

## Email Configuration

### Gmail Setup (Using App Password)

#### Step 1: Enable 2-Factor Authentication
1. Go to https://myaccount.google.com/security
2. Click **2-Step Verification**
3. Complete the setup

#### Step 2: Generate App Password
1. Go to **Security** (https://myaccount.google.com/security)
2. Scroll to **App passwords** (appears after 2FA is enabled)
3. Select **Mail** → **Windows Computer**
4. Generate password (16 characters)
5. Copy this password to `.env` as `SMTP_PASSWORD`

#### Step 3: Add to .env

```env
SMTP_EMAIL=thecriminal9998@gmail.com
SMTP_PASSWORD=your_16_char_app_password
```

### Test Email Service

```powershell
# The backend will test emails when:
# 1. User registers - receives welcome email
# 2. Booking confirmed - receives booking confirmation
# 3. Payment verified - receives payment receipt
```

---

## Database Seeding

### Populate ROYAL Hotels into MongoDB

```powershell
cd "hotel booking system\backend"
node seed.js
```

**Expected output:**
```
✅ Connected to MongoDB
🗑️  Cleared existing hotels
✅ Successfully seeded 6 ROYAL hotels

📍 Seeded Hotels:
1. ROYAL Manhattan Penthouse - $599/night
2. ROYAL Maldives Resort - $799/night
3. ROYAL Swiss Alps Chateau - $649/night
4. ROYAL Tokyo Imperial Suite - $529/night
5. ROYAL Dubai Oasis Palace - $799/night
6. ROYAL Tuscany Villa - $579/night
```

### Verify in MongoDB

```powershell
mongosh
use royal-hotel-booking
db.hotels.find().pretty()
# Should show 6 ROYAL hotels
```

---

## API Testing

### 1. Start Backend Server

```powershell
cd "hotel booking system\backend"
npm start
# Server runs on http://localhost:5000
```

### 2. Test Authentication APIs

**Register User:**
```bash
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "Password123",
  "confirmPassword": "Password123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "id": "user_id",
    "name": "John Doe",
    "email": "john@example.com"
  },
  "token": "eyJhbGc..."
}
```

**Login:**
```bash
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "Password123"
}
```

### 3. Test Protected Routes (with JWT Token)

All booking and user routes require authentication:

```bash
GET /api/users/profile/me
Authorization: Bearer eyJhbGc...
```

### 4. Test Hotel APIs

**Get All Hotels:**
```bash
GET /api/hotels
GET /api/hotels?location=New York
GET /api/hotels?minPrice=500&maxPrice=700
```

**Get Single Hotel:**
```bash
GET /api/hotels/:hotelId
```

### 5. Test Booking with Razorpay

**Create Booking:**
```bash
POST /api/bookings
Authorization: Bearer token
Content-Type: application/json

{
  "hotelId": "hotel_id",
  "checkIn": "2026-05-01",
  "checkOut": "2026-05-05",
  "guests": 2,
  "roomType": "Suite",
  "totalPrice": 2500,
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "phone": "+1234567890"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "razorpayOrder": {
      "orderId": "order_123",
      "amount": 2500,
      "currency": "INR",
      "keyId": "rzp_test_..."
    }
  }
}
```

---

## Frontend Integration

### 1. Authentication Flow

**Update `frontend/src/utils/api.js`:**

```javascript
import axios from 'axios';

const API_URL = 'http://localhost:5000/api';

// Create API client with token support
const apiClient = axios.create({
  baseURL: API_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Add token to every request
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Handle token errors
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Token expired - logout user
      localStorage.removeItem('token');
      localStorage.removeItem('user');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default apiClient;
```

### 2. Register Endpoint

**Create `frontend/pages/Register.js`:**

```javascript
import React, { useState } from 'react';
import axios from 'axios';

export default function Register() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    password: '',
    confirmPassword: '',
  });
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData((prev) => ({ ...prev, [name]: value }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setLoading(true);
    setError('');

    try {
      const response = await axios.post('http://localhost:5000/api/auth/register', formData);
      
      // Save token and user
      localStorage.setItem('token', response.data.token);
      localStorage.setItem('user', JSON.stringify(response.data.data));
      
      // Redirect to home
      window.location.href = '/';
    } catch (err) {
      setError(err.response?.data?.message || 'Registration failed');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="register-container">
      <form onSubmit={handleSubmit}>
        <h2>Register 👑</h2>
        
        <input
          type="text"
          name="name"
          placeholder="Full Name"
          value={formData.name}
          onChange={handleChange}
          required
        />
        
        <input
          type="email"
          name="email"
          placeholder="Email"
          value={formData.email}
          onChange={handleChange}
          required
        />
        
        <input
          type="password"
          name="password"
          placeholder="Password"
          value={formData.password}
          onChange={handleChange}
          required
          minLength="6"
        />
        
        <input
          type="password"
          name="confirmPassword"
          placeholder="Confirm Password"
          value={formData.confirmPassword}
          onChange={handleChange}
          required
        />
        
        {error && <p className="error">{error}</p>}
        
        <button type="submit" disabled={loading}>
          {loading ? 'Registering...' : 'Register'}
        </button>
      </form>
    </div>
  );
}
```

### 3. Payment Integration (Razorpay)

**Update Booking.js to include Razorpay:**

```javascript
// Load Razorpay script
const loadRazorpay = () => {
  return new Promise((resolve) => {
    const script = document.createElement('script');
    script.src = 'https://checkout.razorpay.com/v1/checkout.js';
    script.onload = () => resolve(true);
    document.body.appendChild(script);
  });
};

// Handle payment
const handlePayment = async (razorpayOrder) => {
  await loadRazorpay();

  const options = {
    key: razorpayOrder.keyId,
    amount: razorpayOrder.amount * 100, // Convert to paise
    currency: razorpayOrder.currency,
    order_id: razorpayOrder.orderId,
    receipt: bookingRef,
    handler: async (response) => {
      // Verify payment on backend
      const verifyResponse = await axios.post(
        `http://localhost:5000/api/bookings/verify-payment/${bookingId}`,
        {
          razorpayOrderId: razorpayOrder.orderId,
          razorpayPaymentId: response.razorpay_payment_id,
          razorpaySignature: response.razorpay_signature,
        },
        {
          headers: {
            Authorization: `Bearer ${localStorage.getItem('token')}`,
          },
        }
      );

      if (verifyResponse.data.success) {
        alert('Payment successful! Booking confirmed.');
      }
    },
    prefill: {
      name: `${firstName} ${lastName}`,
      email: email,
      contact: phone,
    },
    theme: {
      color: '#C9A961', // ROYAL Gold
    },
  };

  const rzp = new window.Razorpay(options);
  rzp.open();
};
```

---

## Deployment Checklist

### Before Going Live

- [ ] Change `NODE_ENV` to `production`
- [ ] Update JWT_SECRET to strong random value
- [ ] Move email to production Gmail account (or SendGrid/Mailgun)
- [ ] Configure Razorpay for live mode (not test)
- [ ] Set MONGODB_URI to MongoDB Atlas (cloud)
- [ ] Enable HTTPS on frontend and backend
- [ ] Configure CORS properly
- [ ] Test all payment flows with real cards
- [ ] Set up error logging (Sentry/LogRocket)
- [ ] Add rate limiting on auth endpoints
- [ ] Set up backups for MongoDB

### MongoDB Atlas Setup (Recommended for Production)

1. Go to https://www.mongodb.com/cloud/atlas
2. Create free cluster
3. Get connection string: `mongodb+srv://user:pass@cluster.mongodb.net/royal-hotel-booking`
4. Update `.env` MONGODB_URI

---

## API Endpoints Summary

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (protected)

### Hotels
- `GET /api/hotels` - Get all hotels
- `GET /api/hotels/:id` - Get hotel details
- `POST /api/hotels` - Create hotel (admin)
- `PUT /api/hotels/:id` - Update hotel (admin)
- `DELETE /api/hotels/:id` - Delete hotel (admin)

### Bookings
- `GET /api/bookings` - Get user's bookings (protected)
- `GET /api/bookings/:id` - Get booking details (protected)
- `POST /api/bookings` - Create booking (protected)
- `POST /api/bookings/verify-payment/:id` - Verify Razorpay payment (protected)
- `DELETE /api/bookings/:id` - Cancel booking (protected)

### Users
- `GET /api/users/profile/me` - Get user profile (protected)
- `PUT /api/users/profile/update` - Update user profile (protected)
- `GET /api/users` - Get all users (admin)
- `GET /api/users/:id` - Get user details (admin)

---

## Troubleshooting

### MongoDB Connection Issues
```
Error: connect ECONNREFUSED 127.0.0.1:27017
```
**Solution:** Ensure MongoDB is running. Start with `mongosh` or Docker.

### JWT Token Expired
```
Error: Token is invalid or expired
```
**Solution:** Frontend needs to re-login, token expires in 7 days.

### Razorpay Payment Failed
```
Error: Payment verification failed
```
**Solution:** Verify RAZORPAY_KEY_SECRET is correct, check Payment signature.

### Email Not Sending
```
Error: Invalid login credentials (Gmail)
```
**Solution:** Use App Password, not regular Gmail password. Enable 2FA first.

---

## Next Steps

1. ✅ Setup MongoDB locally
2. ✅ Configure .env with credentials
3. ✅ Seed database with ROYAL hotels
4. ✅ Test backend APIs
5. ✅ Update frontend with authentication
6. ✅ Implement Razorpay payment UI
7. ✅ Test full booking flow
8. ✅ Deploy to production

---

**📧 Support:** concierge@royalhotels.com | **☎️ Phone:** +1 (888) 769-2501
