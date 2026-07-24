# 🎨 Frontend Integration Guide - MongoDB, Auth & Payments

Complete guide to integrate MongoDB authentication, JWT tokens, and Razorpay payments into the React frontend.

---

## 📋 Quick Summary

**What's Changing:**
- ✅ User authentication with JWT tokens
- ✅ Real MongoDB data instead of mock data
- ✅ Razorpay payment integration
- ✅ Email confirmations on booking
- ✅ Protected routes and user context

**Key Files to Create/Update:**
1. `frontend/src/context/AuthContext.js` - Auth state management
2. `frontend/src/utils/api.js` - API client with token support
3. `frontend/pages/Register.js` - New registration page
4. `frontend/pages/Login.js` - Update login page
5. `frontend/pages/Booking.js` - Add Razorpay integration
6. `frontend/components/ProtectedRoute.js` - Route protection

---

## 1️⃣ Create API Client with JWT Support

**File:** `frontend/src/utils/api.js`

```javascript
import axios from 'axios';

const API_URL = 'http://localhost:5000/api';

// Create API client
const api = axios.create({
  baseURL: API_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Add interceptor to include JWT token
api.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => {
    return Promise.reject(error);
  }
);

// Response interceptor to handle 401 errors
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Token expired or unauthorized
      localStorage.removeItem('token');
      localStorage.removeItem('user');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default api;
```

---

## 2️⃣ Create Auth Context for State Management

**File:** `frontend/src/context/AuthContext.js`

```javascript
import React, { createContext, useState, useEffect, useContext } from 'react';
import api from '../utils/api';

const AuthContext = createContext();

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [token, setToken] = useState(localStorage.getItem('token'));
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // Load user data on mount
  useEffect(() => {
    const loadUser = async () => {
      if (token) {
        try {
          const response = await api.get('/auth/me');
          setUser(response.data.data);
        } catch (err) {
          console.error('Failed to load user:', err);
          localStorage.removeItem('token');
          setToken(null);
        }
      }
      setLoading(false);
    };

    loadUser();
  }, [token]);

  const register = async (name, email, password, confirmPassword) => {
    try {
      setError(null);
      const response = await api.post('/auth/register', {
        name,
        email,
        password,
        confirmPassword,
      });

      const { token: newToken, data } = response.data;
      localStorage.setItem('token', newToken);
      localStorage.setItem('user', JSON.stringify(data));
      
      setToken(newToken);
      setUser(data);

      return { success: true, data };
    } catch (err) {
      const errorMsg = err.response?.data?.message || 'Registration failed';
      setError(errorMsg);
      return { success: false, error: errorMsg };
    }
  };

  const login = async (email, password) => {
    try {
      setError(null);
      const response = await api.post('/auth/login', {
        email,
        password,
      });

      const { token: newToken, data } = response.data;
      localStorage.setItem('token', newToken);
      localStorage.setItem('user', JSON.stringify(data));
      
      setToken(newToken);
      setUser(data);

      return { success: true, data };
    } catch (err) {
      const errorMsg = err.response?.data?.message || 'Login failed';
      setError(errorMsg);
      return { success: false, error: errorMsg };
    }
  };

  const logout = () => {
    localStorage.removeItem('token');
    localStorage.removeItem('user');
    setToken(null);
    setUser(null);
  };

  const value = {
    user,
    token,
    loading,
    error,
    register,
    login,
    logout,
    isAuthenticated: !!token,
  };

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
};

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
};
```

---

## 3️⃣ Update App.js to Use Auth Provider

**File:** `frontend/src/App.js`

```javascript
import React from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import { AuthProvider } from './context/AuthContext';
import ProtectedRoute from './components/ProtectedRoute';
import Navbar from './components/Navbar';
import Footer from './components/Footer';
import Home from './pages/Home';
import HotelDetails from './pages/HotelDetails';
import Booking from './pages/Booking';
import MyBookings from './pages/MyBookings';
import AdminPanel from './pages/AdminPanel';
import Register from './pages/Register';
import Login from './pages/Login';
import './App.css';

function App() {
  return (
    <AuthProvider>
      <Router>
        <div className="App">
          <Navbar />
          <Routes>
            {/* Public Routes */}
            <Route path="/" element={<Home />} />
            <Route path="/hotel/:id" element={<HotelDetails />} />
            <Route path="/register" element={<Register />} />
            <Route path="/login" element={<Login />} />

            {/* Protected Routes */}
            <Route
              path="/booking/:id"
              element={
                <ProtectedRoute>
                  <Booking />
                </ProtectedRoute>
              }
            />
            <Route
              path="/my-bookings"
              element={
                <ProtectedRoute>
                  <MyBookings />
                </ProtectedRoute>
              }
            />
            <Route
              path="/admin"
              element={
                <ProtectedRoute>
                  <AdminPanel />
                </ProtectedRoute>
              }
            />
          </Routes>
          <Footer />
        </div>
      </Router>
    </AuthProvider>
  );
}

export default App;
```

---

## 4️⃣ Create Protected Route Component

**File:** `frontend/src/components/ProtectedRoute.js`

```javascript
import React from 'react';
import { Navigate } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';

export default function ProtectedRoute({ children }) {
  const { isAuthenticated, loading } = useAuth();

  if (loading) {
    return (
      <div style={{ padding: '50px', textAlign: 'center' }}>
        <p>Loading...</p>
      </div>
    );
  }

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return children;
}
```

---

## 5️⃣ Create Register Page

**File:** `frontend/src/pages/Register.js`

```javascript
import React, { useState } from 'react';
import { useNavigate, Link } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';
import '../styles/auth.css';

export default function Register() {
  const navigate = useNavigate();
  const { register } = useAuth();
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    password: '',
    confirmPassword: '',
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData((prev) => ({ ...prev, [name]: value }));
    setError('');
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setLoading(true);
    setError('');

    // Validation
    if (!formData.name || !formData.email || !formData.password) {
      setError('Please fill all fields');
      setLoading(false);
      return;
    }

    if (formData.password.length < 6) {
      setError('Password must be at least 6 characters');
      setLoading(false);
      return;
    }

    if (formData.password !== formData.confirmPassword) {
      setError('Passwords do not match');
      setLoading(false);
      return;
    }

    const result = await register(
      formData.name,
      formData.email,
      formData.password,
      formData.confirmPassword
    );

    setLoading(false);

    if (result.success) {
      // Redirect to home after successful registration
      navigate('/');
    } else {
      setError(result.error);
    }
  };

  return (
    <div className="auth-container">
      <div className="auth-card">
        <h1>👑 Create ROYAL Account</h1>
        <p className="auth-subtitle">Join us for luxury bookings</p>

        {error && <div className="auth-error">{error}</div>}

        <form onSubmit={handleSubmit}>
          <div className="form-group">
            <label htmlFor="name">Full Name</label>
            <input
              type="text"
              id="name"
              name="name"
              value={formData.name}
              onChange={handleChange}
              placeholder="Enter your name"
              required
            />
          </div>

          <div className="form-group">
            <label htmlFor="email">Email</label>
            <input
              type="email"
              id="email"
              name="email"
              value={formData.email}
              onChange={handleChange}
              placeholder="Enter your email"
              required
            />
          </div>

          <div className="form-group">
            <label htmlFor="password">Password</label>
            <input
              type="password"
              id="password"
              name="password"
              value={formData.password}
              onChange={handleChange}
              placeholder="Minimum 6 characters"
              required
            />
          </div>

          <div className="form-group">
            <label htmlFor="confirmPassword">Confirm Password</label>
            <input
              type="password"
              id="confirmPassword"
              name="confirmPassword"
              value={formData.confirmPassword}
              onChange={handleChange}
              placeholder="Confirm your password"
              required
            />
          </div>

          <button type="submit" className="auth-button" disabled={loading}>
            {loading ? 'Creating Account...' : 'Create Account'}
          </button>
        </form>

        <p className="auth-footer">
          Already have an account? <Link to="/login">Login here</Link>
        </p>
      </div>
    </div>
  );
}
```

---

## 6️⃣ Create Login Page  

**File:** `frontend/src/pages/Login.js`

```javascript
import React, { useState } from 'react';
import { useNavigate, Link } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';
import '../styles/auth.css';

export default function Login() {
  const navigate = useNavigate();
  const { login } = useAuth();
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');
  const [formData, setFormData] = useState({
    email: '',
    password: '',
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData((prev) => ({ ...prev, [name]: value }));
    setError('');
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setLoading(true);
    setError('');

    const result = await login(formData.email, formData.password);

    setLoading(false);

    if (result.success) {
      navigate('/');
    } else {
      setError(result.error);
    }
  };

  return (
    <div className="auth-container">
      <div className="auth-card">
        <h1>👑 ROYAL Login</h1>
        <p className="auth-subtitle">Access your luxury bookings</p>

        {error && <div className="auth-error">{error}</div>}

        <form onSubmit={handleSubmit}>
          <div className="form-group">
            <label htmlFor="email">Email</label>
            <input
              type="email"
              id="email"
              name="email"
              value={formData.email}
              onChange={handleChange}
              placeholder="Enter your email"
              required
            />
          </div>

          <div className="form-group">
            <label htmlFor="password">Password</label>
            <input
              type="password"
              id="password"
              name="password"
              value={formData.password}
              onChange={handleChange}
              placeholder="Enter your password"
              required
            />
          </div>

          <button type="submit" className="auth-button" disabled={loading}>
            {loading ? 'Logging in...' : 'Login'}
          </button>
        </form>

        <p className="auth-footer">
          Don't have an account? <Link to="/register">Register here</Link>
        </p>
      </div>
    </div>
  );
}
```

---

## 7️⃣ Update Navbar to Show Auth Status

**File:** `frontend/src/components/Navbar.js` (Key changes)

```javascript
import React from 'react';
import { Link } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';
import '../styles/navbar.css';

export default function Navbar() {
  const { user, logout, isAuthenticated } = useAuth();

  const handleLogout = () => {
    logout();
    window.location.href = '/';
  };

  return (
    <nav className="navbar">
      <div className="nav-container">
        <Link to="/" className="nav-logo">
          👑 ROYAL
        </Link>

        <ul className="nav-menu">
          <li className="nav-item">
            <Link to="/" className="nav-link">
              Home
            </Link>
          </li>

          {isAuthenticated ? (
            <>
              <li className="nav-item">
                <Link to="/my-bookings" className="nav-link">
                  My Bookings
                </Link>
              </li>
              <li className="nav-item">
                <span className="nav-user">👤 {user?.name}</span>
              </li>
              <li className="nav-item">
                <button onClick={handleLogout} className="nav-button logout">
                  Logout
                </button>
              </li>
            </>
          ) : (
            <>
              <li className="nav-item">
                <Link to="/login" className="nav-button login">
                  Login
                </Link>
              </li>
              <li className="nav-item">
                <Link to="/register" className="nav-button register">
                  Register
                </Link>
              </li>
            </>
          )}
        </ul>
      </div>
    </nav>
  );
}
```

---

## 8️⃣ Integrate Razorpay in Booking Page

**File:** `frontend/src/pages/Booking.js` (Key additions)

```javascript
import React, { useState, useEffect } from 'react';
import { useParams, useNavigate } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';
import api from '../utils/api';
import '../styles/booking.css';

export default function Booking() {
  const { id } = useParams();
  const navigate = useNavigate();
  const { user } = useAuth();
  const [hotel, setHotel] = useState(null);
  const [bookingData, setBookingData] = useState({
    checkIn: '',
    checkOut: '',
    guests: 1,
    roomType: 'Double',
    firstName: user?.name?.split(' ')[0] || '',
    lastName: user?.name?.split(' ')[1] || '',
    email: user?.email || '',
    phone: user?.phone || '',
  });
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');

  // Load hotel details
  useEffect(() => {
    const loadHotel = async () => {
      try {
        const response = await api.get(`/hotels/${id}`);
        setHotel(response.data.data);
      } catch (err) {
        setError('Failed to load hotel details');
      }
    };
    loadHotel();
  }, [id]);

  const handleChange = (e) => {
    const { name, value } = e.target;
    setBookingData((prev) => ({ ...prev, [name]: value }));
  };

  // Load Razorpay script
  const loadRazorpay = () => {
    return new Promise((resolve) => {
      const script = document.createElement('script');
      script.src = 'https://checkout.razorpay.com/v1/checkout.js';
      script.onload = () => resolve(true);
      script.onerror = () => resolve(false);
      document.body.appendChild(script);
    });
  };

  const handlePayment = async (e) => {
    e.preventDefault();
    setLoading(true);
    setError('');

    try {
      // Calculate price
      const checkInDate = new Date(bookingData.checkIn);
      const checkOutDate = new Date(bookingData.checkOut);
      const nights = Math.ceil((checkOutDate - checkInDate) / (1000 * 60 * 60 * 24));
      const totalPrice = hotel.price * nights;

      // Create booking
      const bookingResponse = await api.post('/bookings', {
        hotelId: id,
        checkIn: bookingData.checkIn,
        checkOut: bookingData.checkOut,
        guests: parseInt(bookingData.guests),
        roomType: bookingData.roomType,
        totalPrice,
        firstName: bookingData.firstName,
        lastName: bookingData.lastName,
        email: bookingData.email,
        phone: bookingData.phone,
      });

      if (!bookingResponse.data.success) {
        throw new Error('Failed to create booking');
      }

      const booking = bookingResponse.data.data;
      const razorpayOrder = bookingResponse.data.data.razorpayOrder;

      // Load Razorpay
      const res = await loadRazorpay();
      if (!res) {
        throw new Error('Failed to load Razorpay');
      }

      // Razorpay options
      const options = {
        key: razorpayOrder.keyId,
        amount: razorpayOrder.amount * 100,
        currency: razorpayOrder.currency,
        order_id: razorpayOrder.orderId,
        handler: async (response) => {
          try {
            // Verify payment
            const verifyResponse = await api.post(
              `/bookings/verify-payment/${booking._id}`,
              {
                razorpayOrderId: razorpayOrder.orderId,
                razorpayPaymentId: response.razorpay_payment_id,
                razorpaySignature: response.razorpay_signature,
              }
            );

            if (verifyResponse.data.success) {
              alert('✅ Payment successful! Booking confirmed.');
              navigate('/my-bookings');
            }
          } catch (err) {
            setError('Payment verification failed');
          } finally {
            setLoading(false);
          }
        },
        prefill: {
          name: `${bookingData.firstName} ${bookingData.lastName}`,
          email: bookingData.email,
          contact: bookingData.phone,
        },
        theme: {
          color: '#C9A961',
        },
      };

      const rzp = new window.Razorpay(options);
      rzp.open();
    } catch (err) {
      setError(err.message || 'Booking failed');
      setLoading(false);
    }
  };

  if (!hotel) return <div className="loading">Loading hotel...</div>;

  return (
    <div className="booking-container">
      <h2>Complete Your Booking</h2>

      {error && <div className="error-message">{error}</div>}

      <form onSubmit={handlePayment}>
        {/* Form fields */}
        <div className="form-group">
          <label>Check-in</label>
          <input
            type="date"
            name="checkIn"
            value={bookingData.checkIn}
            onChange={handleChange}
            required
          />
        </div>

        <div className="form-group">
          <label>Check-out</label>
          <input
            type="date"
            name="checkOut"
            value={bookingData.checkOut}
            onChange={handleChange}
            required
          />
        </div>

        {/* More form fields... */}

        <button type="submit" disabled={loading} className="payment-button">
          {loading ? 'Processing...' : `Pay with Razorpay - ₹${calculateTotal()}`}
        </button>
      </form>
    </div>
  );
}
```

---

## 9️⃣ Create Auth Styling

**File:** `frontend/src/styles/auth.css`

```css
.auth-container {
  min-height: calc(100vh - 200px);
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #2D3436 0%, #1A1A1A 100%);
  padding: 20px;
}

.auth-card {
  background: white;
  border-radius: 15px;
  padding: 40px;
  width: 100%;
  max-width: 400px;
  box-shadow: 0 10px 40px rgba(201, 169, 97, 0.2);
}

.auth-card h1 {
  color: #C9A961;
  margin-bottom: 10px;
  font-size: 28px;
}

.auth-subtitle {
  color: #666;
  margin-bottom: 30px;
}

.auth-error {
  background: #fee;
  color: #c33;
  padding: 12px;
  border-radius: 5px;
  margin-bottom: 20px;
  border-left: 4px solid #c33;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  color: #333;
  font-weight: 600;
}

.form-group input {
  width: 100%;
  padding: 12px;
  border: 2px solid #eee;
  border-radius: 5px;
  font-size: 16px;
  transition: border-color 0.3s;
}

.form-group input:focus {
  outline: none;
  border-color: #C9A961;
}

.auth-button {
  width: 100%;
  padding: 14px;
  background: linear-gradient(135deg, #C9A961 0%, #B5944A 100%);
  color: white;
  border: none;
  border-radius: 5px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s;
}

.auth-button:hover:not(:disabled) {
  transform: scale(1.02);
}

.auth-button:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.auth-footer {
  text-align: center;
  margin-top: 20px;
  color: #666;
}

.auth-footer a {
  color: #C9A961;
  text-decoration: none;
  font-weight: 600;
}

.auth-footer a:hover {
  text-decoration: underline;
}
```

---

## Testing Checklist

- [ ] Can register new user
- [ ] Can login with registered account
- [ ] JWT token stored in localStorage
- [ ] Protected routes redirect to login if not authenticated
- [ ] User info displays in navbar
- [ ] Logout clears token and user
- [ ] Can fetch hotels from MongoDB
- [ ] Can create booking
- [ ] Razorpay payment opens successfully
- [ ] Can verify payment with signature
- [ ] Booking confirmed after payment
- [ ] Confirmation emails sent
- [ ] My Bookings shows all user bookings

---

## Common Issues

**Token not being sent:**
- Ensure api client has Authorization header interceptor
- Check token is stored in localStorage

**401 Unauthorized errors:**
- Verify JWT token hasn't expired
- Check backend JWT_SECRET matches
- Try logging in again

**Razorpay not loading:**
- Verify Key ID from Razorpay dashboard
- Check internet connection
- Ensure script loads from CDN

---

**👑 ROYAL Hotels Frontend is Ready!**
