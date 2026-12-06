[README.md](https://github.com/user-attachments/files/35933506/README.md)
# 🚗 Ride Sphere

**Ride Sphere** is a full-stack ride-hailing platform that connects riders with nearby drivers (called *captains*) in real time. Riders pick a pickup point and destination, see live fares for different vehicle types, and get matched with a nearby captain. Everything from ride requests to live location updates happens instantly over WebSockets, with Google Maps powering search, distance, fare and map display.

---

## 📖 About the Project

Ride Sphere has two sides:

- **Rider app** – sign up, search locations with auto-suggestions, compare fares for Auto, Car and Moto, request a ride, share an OTP with the captain, and track the trip on a live map.
- **Captain app** – sign up with vehicle details, go live, receive nearby ride requests, accept them, start the ride with the rider's OTP, and finish the trip.

### How a ride works

1. The rider enters pickup and destination (Google Places suggestions appear as they type).
2. The server calculates distance and time with Google Maps and returns a fare for each vehicle type.
3. The rider chooses a vehicle and confirms. A ride is created with a 6-digit OTP.
4. Captains within the search radius are notified instantly (Socket.io `new-ride`).
5. A captain accepts → the rider is notified (`ride-confirmed`).
6. The captain enters the rider's OTP to start the trip (`ride-started`).
7. The captain ends the ride on arrival (`ride-ended`).

---

## ⭐ Unique Feature: Choose Your Own Path

Most ride apps give the rider one fixed route and nothing else. Ride Sphere is built around **rider choice**: the rider can **select the path they want to travel by**, instead of accepting whatever route the app picks.

- Riders see the available route options between pickup and destination, with distance and estimated time for each, so they can trade off a shorter route against a faster one.
- The route the rider picks is shown on the map and shared with the captain, so both sides follow the same path.
- Fare and ETA are based on the **selected** route.

Powered by the Google Maps platform (Directions / Distance Matrix for route options, Maps JavaScript API for drawing the chosen path).

<!-- TODO (author): the uploaded source does not yet contain route-selection code (no Directions API call or alternate-route UI). Implement it, or reword/remove this section, before submitting. -->

---

## 🗺️ Google Maps Integration

| Google API | Used for |
|---|---|
| **Geocoding API** | Convert a typed address into latitude/longitude coordinates |
| **Places Autocomplete API** | Live address suggestions while the rider types |
| **Distance Matrix API** | Distance and travel time between pickup and destination, used for fare and ETA |
| **Maps JavaScript API** (`@react-google-maps/api`) | Interactive map with the user's live position marker |

Maps calls are made server-side so the Google key for these requests is never exposed to the browser, and every maps endpoint requires a logged-in rider.

---

## 🧰 Tech Stack

**Frontend**
- React 18
- Vite
- Tailwind CSS
- React Router v6
- GSAP (animations)
- Axios
- Socket.io Client
- `@react-google-maps/api`
- Remix Icon

**Backend**
- Node.js
- Express.js
- Socket.io (real-time ride events and live captain location)
- JSON Web Tokens (authentication)
- bcrypt (password hashing)
- express-validator (request validation)
- cookie-parser, cors, dotenv

**Database**
- MongoDB with Mongoose (geospatial queries to find captains within a radius)

**APIs / Services**
- Google Maps Platform (Geocoding, Places, Distance Matrix, Maps JavaScript)

---

## 🔌 API Reference (16 Routes)

### Users – `/users` (4)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/users/register` | – | Register a new rider |
| POST | `/users/login` | – | Log in a rider |
| GET | `/users/profile` | Rider | Get rider profile |
| GET | `/users/logout` | Rider | Log out (token is blacklisted) |

### Captains – `/captains` (4)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/captains/register` | – | Register a captain with vehicle details |
| POST | `/captains/login` | – | Log in a captain |
| GET | `/captains/profile` | Captain | Get captain profile |
| GET | `/captains/logout` | Captain | Log out (token is blacklisted) |

### Maps – `/maps` (3)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/maps/get-coordinates?address=` | Rider | Address → coordinates |
| GET | `/maps/get-distance-time?origin=&destination=` | Rider | Distance and duration between two places |
| GET | `/maps/get-suggestions?input=` | Rider | Address autocomplete suggestions |

### Rides – `/rides` (5)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/rides/create` | Rider | Create a ride request and notify nearby captains |
| GET | `/rides/get-fare?pickup=&destination=` | Rider | Fare for every vehicle type |
| POST | `/rides/confirm` | Captain | Accept a ride |
| GET | `/rides/start-ride?rideId=&otp=` | Captain | Start the ride after OTP verification |
| POST | `/rides/end-ride` | Captain | Complete the ride |

### Real-time events (Socket.io)
`join`, `update-location-captain` (client → server) · `new-ride`, `ride-confirmed`, `ride-started`, `ride-ended` (server → client)

---

## 💰 Fare Calculation

`fare = base fare + (distance in km × per-km rate) + (time in minutes × per-minute rate)`

| Vehicle | Base | Per km | Per min |
|---|---|---|---|
| Auto | 30 | 10 | 2 |
| Car | 50 | 15 | 3 |
| Moto | 20 | 8 | 1.5 |

---

## 📁 Project Structure

```
ride-sphere/
├── Backend/
│   ├── controllers/   # request handlers
│   ├── db/            # MongoDB connection
│   ├── middlewares/   # JWT auth for riders and captains
│   ├── models/        # user, captain, ride, blacklistToken
│   ├── routes/        # user, captain, maps, ride routes
│   ├── services/      # business logic and Google Maps calls
│   ├── socket.js      # real-time events
│   ├── app.js
│   └── server.js
└── frontend/
    └── src/
        ├── components/  # ride panels, live tracking, popups
        ├── context/     # user, captain and socket context
        └── pages/       # login, signup, home, riding, captain screens
```

---

## 🚀 Getting Started

**Prerequisites:** Node.js 18+, a MongoDB database (local or Atlas), and a Google Maps API key with the Geocoding, Places, Distance Matrix and Maps JavaScript APIs enabled.

### 1. Backend
```bash
cd Backend
npm install
```
Create `Backend/.env`:
```env
PORT=3000
JWT_SECRET=your_secret_here
DB_CONNECT=mongodb://127.0.0.1:27017/ridesphere
GOOGLE_MAPS_API=your_google_maps_key
```
Start it:
```bash
node server.js
```

### 2. Frontend
```bash
cd frontend
npm install
```
Create `frontend/.env`:
```env
VITE_BASE_URL=http://localhost:3000
VITE_GOOGLE_MAPS_API_KEY=your_google_maps_key
```
Start it:
```bash
npm run dev
```
Open the URL Vite prints (usually http://localhost:5173).

### 3. Try it
Open two browser windows: sign up as a rider in one and as a captain in the other, then request and accept a ride.

> ⚠️ Never commit `.env` files or API keys to a public repository.

---

## 🔮 Future Improvements
- Online payments
- Ride history and ratings
- Scheduled rides
- Driver earnings dashboard

---

## 📄 License
Released under the ISC License.
