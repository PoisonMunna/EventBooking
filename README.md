# 🎟️ EventHub — Event Booking System

A fully functional event booking platform built with **pure HTML, CSS, and JavaScript**.  
No frameworks. No libraries. No build tools. Just clean vanilla code that prevents overbooking through smart logic.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

---

## 🌐 Live Demo

👉 [Click here to view the project](https://poisonmunna.github.io/EventBooking/)

---

## 📸 Features

### 📅 Events Page
- Browse 8 pre-loaded events across 6 categories
- Search events by name or venue in real-time
- Filter by category (Music, Tech, Sports, Art, Food, Business)
- Real-time seat availability with animated progress bars
- Color-coded availability (Green → Yellow → Red)
- View pricing for all ticket tiers (General, VIP, Premium)
- Status badges (Upcoming, Sold Out, Cancelled, Completed)

### 🎫 Booking System
- Interactive booking modal with smooth animations
- Choose ticket tier with visual selector
- Quantity controls with +/- buttons
- Real-time price calculation as you select options
- Form validation (name, email, quantity)
- Overbooking prevention with clear error messages
- Animated booking confirmation popup
- Sold-out tier detection and auto-disable

### 📋 My Bookings
- View complete booking history
- Dashboard with stats (Active bookings, Cancelled, Total spent)
- Cancel bookings with confirmation dialog
- Cancelled bookings restore seat availability
- Status tracking with color-coded badges (Confirmed / Cancelled)
- Detailed booking info (event, tier, quantity, price, date)

### ➕ Create Event
- Create custom events with complete details
- Set title, description, date, time, venue, organizer
- Choose category from dropdown
- Pick event emoji from visual emoji grid
- Configure seat capacity for each tier
- Set pricing for General, VIP, and Premium tiers
- New events appear instantly at top of events list
- Success confirmation after creation

---

## 🎪 Pre-loaded Events

| Event                    | Category | General  | VIP      | Premium  | Seats    |
|--------------------------|----------|----------|----------|----------|----------|
| Summer Music Festival    | Music    | $49.99   | $149.99  | $299.99  | 630      |
| Tech Conference 2025     | Tech     | $99.99   | $249.99  | $499.99  | 365      |
| City Marathon 2025       | Sports   | $25.00   | $75.00   | $150.00  | 1,250    |
| Art Gallery Opening      | Art      | $35.00   | $85.00   | $175.00  | 200      |
| Food & Wine Festival     | Food     | $45.00   | $120.00  | $250.00  | 500      |
| Startup Pitch Night      | Business | $15.00   | $55.00   | $100.00  | 260      |
| Jazz Night Live ⚠️       | Music    | $39.99   | $89.99   | $179.99  | 158      |
| AI Workshop              | Tech     | $79.99   | $149.99  | $299.99  | 80       |

> ⚠️ Jazz Night Live starts **almost sold out** — perfect for testing overbooking prevention!

---

## 🚀 Getting Started

### Prerequisites

- Any modern web browser (Chrome, Firefox, Edge, Safari)
- That's it! No installations needed.

### How to Run

```bash
# Option 1: Double-click to open
Just open index.html in your browser

# Option 2: VS Code Live Server
1. Install "Live Server" extension
2. Right-click index.html → "Open with Live Server"

# Option 3: Terminal
# Mac/Linux
open index.html

# Windows
start index.html

```
## 🚀 Project Structure

```bash

event-booking/  
├── index.html              # Main HTML structure with all sections  
├── css/  
│   └── style.css           # Complete styles with animations  
├── js/  
│   ├── data.js             # Event data (8 events, categories, tiers)  
│   ├── booking.js          # Core booking logic  
│   │                         ├── bookEvent() — book with validation  
│   │                         ├── cancelBooking() — cancel & restore seats  
│   │                         ├── createEvent() — add new events  
│   │                         ├── getAvailableSeats() — check availability  
│   │                         └── calculateTotals() — price calculations  
│   ├── ui.js               # DOM rendering  
│   │                         ├── renderEvents() — event cards grid  
│   │                         ├── renderBookings() — booking history  
│   │                         ├── renderModal() — booking form modal  
│   │                         ├── renderCreateForm() — event creation form  
│   │                         └── showNotification() — success/error popups  
│   └── app.js              # App initialization & event listeners  
├── assets/  
│   └── screenshots/        # Project screenshots (optional)  
└── README.md               # This file  

```
## 👨‍💻 Author

- GitHub: [@PoisonMunna](https://github.com/PoisonMunna)
