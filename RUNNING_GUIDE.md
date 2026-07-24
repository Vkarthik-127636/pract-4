# 🚀 STEP-BY-STEP RUNNING GUIDE

Follow these exact steps to run the Hotel Booking System project on your computer.

## Prerequisites Check

Before starting, verify you have these installed:

1. **Check Node.js Installation:**
   - Open Command Prompt or PowerShell
   - Type: `node --version`
   - Type: `npm --version`
   - If you see version numbers, you're good! Otherwise, [download Node.js](https://nodejs.org/)

---

## STEP 1: Open Two Terminals (This is Important!)

You need **TWO terminal windows** - one for backend, one for frontend.

**In Windows:**
- Right-click on Command Prompt/PowerShell
- Select "Run as administrator"
- Repeat to open another window

**In Mac:**
- Open Terminal (Cmd + Space → type "terminal")
- Open it twice (or use tabs)

---

## STEP 2: Start the Backend (Terminal 1)

1. **Navigate to backend folder:**
```
cd /path/to/hotel\ booking\ system/backend
```

**On Windows, it might look like:**
```
cd "C:\Users\YourUsername\OneDrive\Desktop\hotel booking system\backend"
```

2. **Install dependencies (first time only):**
```
npm install
```

Wait for it to complete (this takes 1-2 minutes).

3. **Start the server:**
```
npm start
```

✅ You should see:
```
🚀 Server running on port 5000
📍 API URL: http://localhost:5000/api
🏨 Hotel Booking System Backend started!
```

**Keep this terminal window open!** ← Important

---

## STEP 3: Start the Frontend (Terminal 2)

In your second terminal window:

1. **Navigate to frontend folder:**
```
cd /path/to/hotel\ booking\ system/frontend
```

**On Windows:**
```
cd "C:\Users\YourUsername\OneDrive\Desktop\hotel booking system\frontend"
```

2. **Install dependencies (first time only):**
```
npm install
```

Wait for it to complete (this takes 2-3 minutes for first time).

3. **Start the React app:**
```
npm start
```

✅ You should see:
```
Compiled successfully!

You can now view hotel-booking-frontend in the browser.

  Local:            http://localhost:3000
```

**A browser window should automatically open** at `http://localhost:3000`

---

## STEP 4: Test Everything

Now you should see the Hotel Booking System homepage! 🎉

### Test These Features:

1. **Homepage** ✓
   - See hotel cards displayed
   - Use search filters (location, price, rating)
   - Click "Search" button

2. **Hotel Details** ✓
   - Click on any hotel card
   - View amenities and reviews
   - Click "Book Now"

3. **Booking** ✓
   - Enter check-in and check-out dates
   - Select number of guests and room type
   - Click "Continue to Confirmation"
   - Enter your details
   - Click "Confirm Booking"
   - You should see a success message

4. **My Bookings** ✓
   - Click "Login" in top-right
   - Enter any email and password
   - After booking, click "My Bookings"
   - You should see your booking listed

5. **Admin Panel** ✓
   - Visit `http://localhost:3000/admin` in browser
   - View dashboard statistics
   - See hotel and user tables

---

## Keeping Projects Running

### Daily Usage:
1. Open Terminal 1 → `npm start` in backend folder
2. Wait for "Server running on port 5000"
3. Open Terminal 2 → `npm start` in frontend folder
4. Wait for browser to open automatically
5. Done! Use the app

### When Done:
- Press `Ctrl + C` in both terminals to stop
- Close terminals

---

## How to Stop & Restart

**To Stop:**
- Press `Ctrl + C` in each terminal window
- Type `Y` and press Enter if asked

**To Restart:**
- In terminal 1: `npm start`
- In terminal 2: `npm start`

---

## Pro Tips 💡

1. **Don't close the terminal windows** - Keep them running while using the app
2. **Two terminals are required** - Backend and frontend must run simultaneously
3. **Keep browser tab open** - Switching between pages is normal
4. **Mobile testing** - Press F12 in browser → Toggle device toolbar to test mobile view
5. **Clear cache** - If seeing old content, press Ctrl+Shift+Delete in browser

---

## Common Issues & Solutions

### Issue: "Port 5000 is already in use"

**Solution:**
```bash
# Windows
netstat -ano | findstr :5000
taskkill /PID [number from above] /F

# Mac/Linux
lsof -i :5000
kill -9 [number from above]
```

Then try `npm start` again.

---

### Issue: npm install fails

**Solution:**
```bash
# Delete old dependencies
rmdir /s /q node_modules

# Try installing again
npm install
```

---

### Issue: Browser shows blank page

**Checklist:**
- [ ] Backend is running (Terminal 1)
- [ ] Frontend is running (Terminal 2)
- [ ] URL is `http://localhost:3000`
- [ ] Press F12, check console for errors
- [ ] Clear browser cache (Ctrl+Shift+Delete)
- [ ] Refresh page (Ctrl+R)

---

### Issue: Bookings not saving

**This is normal!** Currently, data is stored in memory (RAM). It resets when the backend restarts. This is fine for testing.

For permanent storage, you'd need MongoDB (advanced).

---

## Editing Code

You can edit code while the app is running! Changes automatically reload:

1. Open files in VS Code (or any editor)
2. Make changes
3. Save file (Ctrl+S)
4. **Frontend:** Page auto-refreshes in browser
5. **Backend:** Server auto-restarts (if using `nodemon` - it's optional)

---

## Project File Locations

**Frontend files to edit:**
```
frontend/src/pages/     (Home, Booking, etc.)
frontend/src/components/ (Navbar, Cards, etc.)
frontend/src/styles/    (CSS files)
```

**Backend files to edit:**
```
backend/routes/         (API endpoints)
backend/models/         (Data structure)
backend/server.js       (Main server file)
```

---

## Next Steps

Now that it's running:

1. **Explore the code** - See how React components are built
2. **Modify colors** - Change color scheme in CSS files
3. **Add features** - Create new pages or components
4. **Connect real database** - Replace mock data with MongoDB
5. **Deploy** - Put on web so others can use it

---

## Code Examples

### Adding a new page:

1. Create `frontend/src/pages/NewPage.js`
2. Add it to the router in `App.js`
3. Link to it from navigation

### Modifying hotel data:

1. Edit `backend/models/database.js`
2. Restart backend (Ctrl+C, then `npm start`)
3. Changes are applied

### Changing colors:

1. Find CSS files in `frontend/src/styles/`
2. Look for `#cd5c5c` (main color)
3. Change to any hex color
4. Page auto-refreshes

---

## Need Help?

Check the main [README.md](./README.md) for more detailed documentation.

Key files:
- **API Documentation:** `backend/API_DOCS.md`
- **Project Structure:** See README.md
- **Features List:** See README.md

---

## Success Checklist ✅

- [ ] Node.js and npm are installed
- [ ] Backend is running on port 5000
- [ ] Frontend is running on port 3000
- [ ] Browser shows Hotel Booking homepage
- [ ] Can search hotels
- [ ] Can view hotel details
- [ ] Can complete booking
- [ ] Can view bookings after login
- [ ] Admin panel works

If all are checked, **you're ready to go!** 🎉

---

## Keep Going! 🚀

You now have a working full-stack hotel booking system. Next:
1. Explore the code
2. Modify it to learn
3. Add new features
4. Deploy it online

**Happy coding!** 💻
