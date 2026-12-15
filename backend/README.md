# Progressive web app with geolocation: backend

The Express API and Socket.IO server behind the [geolocation PWA](../README.md). It handles accounts, friends and rooms, stores insights and chat messages, and receives photo uploads.

## Running

```bash
npm install
cp .env.sample .env   # optional, defaults to a local MongoDB
npm run local         # development, with nodemon
npm start             # production, with PM2
npm test              # ESLint + tape tests
```

The API and Socket.IO both listen on `PORT` (default `8080`). Socket.IO uses two namespaces: `/map` for insights and location updates, and `/chat` for room messages. Uploaded photos are saved to `uploads/` and served from `/uploads`.

## Authentication

Authentication uses Passport with a local strategy and server-side sessions stored in MongoDB (`connect-mongo`). After `POST /api/login`, the session cookie authenticates every request marked "auth" below.

## Responses

Every endpoint answers with the same envelope:

```javascript
{ success: true,  data: ... }            // or msg: "..."
{ success: false, msg: "what went wrong" }
```

## Endpoints

| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | `/api/register` | | Create an account |
| POST | `/api/login` | | Log in and start a session |
| POST | `/api/logout` | auth | End the session |
| GET | `/api/user/:username` | auth | User profile and friends |
| GET | `/api/user/:username/history` | auth | User activity history |
| GET | `/api/friend-request/:username` | auth | Pending requests for a user |
| POST | `/api/friend-request/check` | auth | Check whether two users are friends or have a pending request |
| POST | `/api/friend-request/add` | auth | Send a request |
| POST | `/api/friend-request/confirm` | auth | Accept a request |
| DELETE | `/api/friend-request/:id` | auth | Decline or delete a request |
| GET | `/api/room/:mode` | auth | List rooms of a type |
| GET | `/api/room/get/:id` | auth | One room by id |
| PUT | `/api/room/:id` | auth | Update room data |
| GET | `/api/room/metadata/:id` | auth | Insights in a room |
| PUT | `/api/room/metadata/:id` | auth | Add an insight |
| PUT | `/api/room/metadata-media/:id` | auth | Add an insight with a photo (multipart) |
| PUT | `/api/room/location/:id` | auth | Update the user's location |
| PUT | `/api/room/messages/:id` | auth | Add a chat message |
| POST | `/api/room/create` | auth | Create a room |
| POST | `/api/room/join` | auth | Join a room |
| POST | `/api/room/leave` | auth | Leave a room |
| DELETE | `/api/room/:id` | auth | Delete a room |

The routes and their request validation are in [`config/routes.js`](config/routes.js) and [`app/controllers`](app/controllers).

## Data model

```
 User                      Room
 ----                      ----
 username, hash, salt      name (unique), roomType
 about                     users[], time
 friends[]                 roomData[]        (insights, GeoJSON)
 history[]                   properties { time, name, value,
 location (GeoJSON point)                 amenity, author }
                             geometry   { type, coordinates }
 FriendRequest             roomMessages[]
 -------------               { message, sender, time }
 sender, receiver, time
```

`amenity` holds the file name of an uploaded photo. The full schemas are documented in [`../docs/definitions-api.md`](../docs/definitions-api.md) (Serbian).
