# 🏨 ROYAL Hotels - Premium Luxury Hotel Booking System

A comprehensive full-stack luxury hotel booking application similar to OYO/Booking.com, built with React, Node.js/Express, featuring premium UI and curated luxury properties worldwide.

## 📋 Features

✅ **Premium Hotel Listings** - Browse handpicked luxury hotels globally
✅ **Advanced Search Filters** - Filter by location, price range, and guest ratings
✅ **Hotel Details Page** - View exclusive amenities, guest reviews, and premium services
✅ **Luxury Booking System** - Multi-step booking with detailed payment summary
✅ **Member Dashboard** - Manage bookings with exclusive member benefits
✅ **Admin Panel** - Comprehensive management for hotels, users, and bookings
✅ **Elite Design** - Premium UI with gold accents and modern animations
✅ **Fully Responsive** - Optimized for desktop, tablet, and mobile devices

## 🛠️ Tech Stack

**Frontend:**
- React 18
- React Router DOM (navigation)
- Axios (API calls)
- React Icons (beautiful icons)
- Pure CSS (responsive designs)

**Backend:**
- Node.js
- Express.js
- CORS (cross-origin requests)
- Dotenv (environment variables)

## 📁 Project Structure

```
hotel-booking-system/
├── frontend/                 # React frontend application
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   ├── pages/           # Page components
│   │   ├── styles/          # CSS files
│   │   ├── App.js           # Main app component
│   │   └── index.js         # React entry point
│   ├── public/
│   │   └── index.html
│   ├── package.json
│   └── .env
│
├── backend/                  # Express backend API
│   ├── routes/              # API routes
│   ├── models/              # Data models
│   ├── server.js            # Express server
│   ├── package.json
│   └── .env
│
└── README.md
```

## 🚀 Quick Start Guide

### Prerequisites
Make sure you have installed:
- **Node.js** (v14 or higher) - [Download](https://nodejs.org/)
- **npm** (comes with Node.js)
- **Git** (optional, for version control)

### Step 1: Backend Setup

1. **Open Terminal/Command Prompt** and navigate to backend folder:
```bash
cd "hotel booking system/backend"
```

2. **Install dependencies:**
```bash
npm install
```

3. **Start the backend server:**
```bash
npm start
```

You should see:
```
🚀 Server running on port 5000
📍 API URL: http://localhost:5000/api
🏨 Hotel Booking System Backend started!
```

✅ **Backend is now running on:** `http://localhost:5000`

---

### Step 2: Frontend Setup (In a NEW Terminal)

1. **Open a new terminal** and navigate to frontend folder:
```bash
cd "hotel booking system/frontend"
```

2. **Install dependencies:**
```bash
npm install
```

This may take 2-5 minutes the first time.

3. **Start the frontend application:**
```bash
npm start
```

The application will automatically open in your browser at `http://localhost:3000`

You'll see:
```
Compiled successfully!

You can now view hotel-booking-frontend in the browser.

  Local:            http://localhost:3000
```

✅ **Frontend is now running on:** `http://localhost:3000`

---

## 🎯 Testing the Application

### Home Page
- Visit `http://localhost:3000`
- You'll see featured hotels with search filters
- Try searching by location, price range, or rating

### Hotel Details
- Click on any hotel card
- View full details, amenities, and reviews
- Check pricing information

### Booking
- Click "Book Now" on any hotel
- Fill in check-in and check-out dates
- Enter guest details
- Confirm booking

### My Bookings
- Click "Login" in the navbar
- Use any email to log in
- View your bookings after making one
- Cancel bookings if needed

### Admin Panel
- Visit `http://localhost:3000/admin`
- View dashboard statistics
- Manage hotels, users, and bookings

---

## 📱 Responsive Testing

The application is fully responsive. Test different screen sizes:

- **Desktop:** Open in full-screen browser
- **Tablet:** Press F12 → Toggle device toolbar → Select tablet size
- **Mobile:** Press F12 → Toggle device toolbar → Select mobile size

---

## 🔧 Troubleshooting

### Port Already in Use

If you get error: "Port 5000 is already in use"

**Windows:**
```bash
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

**Mac/Linux:**
```bash
lsof -i :5000
kill -9 <PID>
```

### npm install errors

Delete `node_modules` folder and try again:
```bash
rmdir /s /q node_modules
npm install
```

### Blank page or not loading

1. Make sure both backend and frontend are running
2. Check browser console (F12) for errors
3. Clear browser cache (Ctrl+Shift+Delete)
4. Try reloading page (Ctrl+R)

### API not connecting

1. Make sure backend is running on port 5000
2. Check that proxy in `frontend/.env` is set to `http://localhost:5000/api`
3. Check browser console for CORS errors

---

## 🎨 UI/UX Features

- **Luxury Color Palette:** Gold (#C9A961) with deep navy (#2D3436)
- **Premium Typography:** Poppins font for sophisticated elegance
- **Smooth Animations:** Fade-in and slide-up transitions
- **Hover Effects:** Interactive premium card interactions
- **Mobile-First Design:** Perfect on all device sizes
- **Professional Icons:** Beautiful and responsive icons

---

## 📊 Features Breakdown

### Home Page
- Hero section with call-to-action
- Search and filter functionality
- Hotel grid with cards showing price, rating, and reviews
- Benefits section explaining why choose HotelHub
- Footer with links and contact info

### Hotel Details Page
- Large hotel image/emoji
- Detailed information and full description
- Amenities with icons
- Check-in/check-out times
- Cancellation policy
- Guest reviews section
- Book Now button

### Booking Page
- Multi-step form (details → confirmation)
- Date picker for check-in and check-out
- Room type selection
- Guest count selector
- Personal information form
- Real-time price calculation
- Booking summary sidebar
- Total amount with taxes

### My Bookings Page
- Display all user bookings
- Booking status (Confirmed, Pending)
- Booking details (dates, guests, location)
- View details button
- Cancel booking option
- Empty state if no bookings

### Admin Panel
- Dashboard with statistics
- Hotel management table
- User management table
- Booking management interface
- Edit and delete options

---

## 💾 Data Persistence

Currently, data is stored in memory (resets when server restarts).

To add persistent database (MongoDB):

1. Install Mongoose:
```bash
npm install mongoose
```

2. Update `backend/models/database.js` to use MongoDB
3. Update routes to work with Mongoose models

---

## 🔐 Security Notes (For Production)

- Hash passwords using bcryptjs
- Use JWT tokens for authentication
- Validate all inputs on backend
- Use HTTPS instead of HTTP
- Store sensitive data in environment variables
- Implement rate limiting
- Use MongoDB Atlas for cloud database

---

## 📚 API Endpoints

### Hotels
```
GET    /api/hotels                      # Get all hotels
GET    /api/hotels?location=New+York    # Search hotels
GET    /api/hotels/:id                  # Get hotel by ID
POST   /api/hotels                      # Create hotel
PUT    /api/hotels/:id                  # Update hotel
DELETE /api/hotels/:id                  # Delete hotel
```

### Bookings
```
GET    /api/bookings                    # Get all bookings
GET    /api/bookings/:id                # Get booking by ID
POST   /api/bookings                    # Create booking
PUT    /api/bookings/:id                # Update booking
DELETE /api/bookings/:id                # Cancel booking
```

### Users
```
GET    /api/users                       # Get all users
GET    /api/users/:id                   # Get user by ID
POST   /api/users                       # Create user
PUT    /api/users/:id                   # Update user
```

### Auth
```
POST   /api/auth/register               # Register user
POST   /api/auth/login                  # Login user
```

Full API documentation available in `backend/API_DOCS.md`

---

## 🎓 Learning Resources

- [React Documentation](https://react.dev)
- [Express.js Guide](https://expressjs.com)
- [React Router](https://reactrouter.com)
- [CSS Guide](https://developer.mozilla.org/en-US/docs/Web/CSS)

---

## 📞 Support

For issues or questions:
1. Check the troubleshooting section above
2. Check browser console (F12) for errors
3. Verify both frontend and backend are running
4. Try restarting both services

---

## 📝 Future Enhancements

- [ ] Real database (MongoDB/PostgreSQL)
- [ ] User authentication with JWT
- [ ] Payment gateway integration
- [ ] Email notifications
- [ ] Image uploads
- [ ] Rating and review system
- [ ] Wishlist functionality
- [ ] Advanced search filters
- [ ] Google Maps integration
- [ ] Multi-language support

---

## 📄 License

This project is open source and available for learning and development purposes.

---

**Happy Booking! 🎉**

Built with ❤️ using React and Node.js
