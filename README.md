# Progressive web app with geolocation

A prototype of a location-based crowdsourcing app, built as a progressive web app in 2020. People join a themed room and share short "insights" pinned to where they are standing: air quality readings, places worth visiting, traffic jams and road blocks. Everyone in the room sees new insights appear on a shared map in real time and can talk about them in the room chat.

The project started as a fork of `mern-structured`, my graph visualization app, and reuses its accounts, rooms and real-time layers. The graph features are replaced by maps and geolocation.

![Landing page](docs/images/screenshot-intro.png)

## Rooms

| Room | Insights |
|---|---|
| Air pollution insights | Air quality notes and measurements around the city |
| Places and locations sightseeing | Places worth visiting, with photos |
| Traffic and roadblock insights | Jams, closures and other road problems |

| Rooms | Map room | New insight | Dashboard |
|---|---|---|---|
| ![Room list](docs/images/screenshot-home.png) | ![Room with the shared map](docs/images/screenshot-room.png) | ![Adding an insight](docs/images/screenshot-insight.png) | ![Statistics dashboard](docs/images/screenshot-dashboard.png) |

An insight records the user's current position, a name, a value or description, and optionally a photo. Insights and messages are stored with the room, so they survive between sessions. The map shows them as markers and as a heatmap. The `/dashboard` page charts totals across rooms.

## How it works

```
 Browser (PWA, installable, works offline for the shell)
 +--------------------------------------------------+
 | navigator.geolocation.watchPosition()            |
 |          |                                       |
 |          v                                       |
 | withGeolocation --> Leaflet map + heatmap layer  |
 |          |                                       |
 | withIO (/map)        withIOMessaging (/chat)     |
 +----------|---------------------|-----------------+
            |   WebSocket         |
            v                     v
 +--------------------------------------------------+
 | Node.js server :8080                             |
 |   Express REST API     Socket.IO: /map, /chat    |
 |   rooms, insights,     broadcasts to everyone    |
 |   messages, uploads    in the same room          |
 +-------------------------+------------------------+
                           |
                 +---------v---------+
                 | MongoDB           |
                 | users, rooms with |
                 | GeoJSON insights  |
                 +-------------------+
```

The service worker from Create React App caches the app shell, so the app can be installed on a phone and opens without a network connection. The browser's Geolocation API tracks the user's position while the room is open. Rooms reuse the higher-order component pattern from structured: `withGeolocation`, `withMapElements` and the three `withMetadata*` HOCs add the location and room-type behavior to a shared `Room` component.

Insights are stored as GeoJSON features (`geometry.coordinates` plus `properties`). The data model and the socket message formats are described in [`docs/definitions-api.md`](docs/definitions-api.md) and [`docs/definitions-communication.md`](docs/definitions-communication.md) (both in Serbian), and the endpoints in [`backend/README.md`](backend/README.md).

## Tech stack

React, Redux (with thunk), Material UI, Leaflet with react-leaflet and simpleheat, Recharts, Socket.IO, Express, Passport, MongoDB with Mongoose.

## Getting started

You need Node.js and either a local MongoDB instance or a MongoDB connection string.

```bash
# backend: API and Socket.IO on :8080
cd backend
npm install
cp .env.sample .env      # optional: set MONGODB_URL
npm run local

# frontend: dev server on :3000
cd ..
npm install
npm start
```

The frontend expects the backend at `http://localhost:8080`. To point it elsewhere, change the URLs in [`src/utils/constantsAPI.js`](src/utils/constantsAPI.js). Geolocation only works on `localhost` or over HTTPS.

The `app.yaml` files were used for deploying the frontend and backend to Google App Engine.

## License

MIT, see [LICENSE](LICENSE).
