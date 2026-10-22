# Toy Store

A full-stack online store for toys and games, built with the **MERN** stack. Customers browse the catalog and manage a shopping basket; administrators manage the catalog. The REST API uses **JWT authentication** with **bcrypt**-hashed passwords, and the React client uses **Redux Toolkit (RTK Query)** for state and data fetching.

![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_8-47A248?logo=mongodb&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-RTK_Query-764ABC?logo=redux&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens)

## Features

**Customers**
- Registration and login (passwords hashed with bcrypt, session via JWT)
- Browse the games catalog
- Shopping basket: add a game, increase or decrease its quantity, remove a game, or empty the basket
- Basket total calculated on the server from the current prices in the database

**Administrators**
- Add, edit, and delete games in the catalog
- Role-aware interface: admin screens and actions are shown only to the `Admin` role

## Tech Stack

| Layer | Technologies |
|-------|--------------|
| **Backend** | Node.js, Express 5, Mongoose 8, MongoDB |
| **Security** | JSON Web Tokens (`jsonwebtoken`), bcrypt, CORS allow-list, secrets in `.env` |
| **Frontend** | React 19, React Router 7, Redux Toolkit with RTK Query, PrimeReact / PrimeFlex |
| **Tooling** | Create React App, nodemon, `jwt-decode` |

## Architecture

```
┌──────────────────────────┐   REST / JSON + JWT   ┌──────────────────────────┐      ┌───────────┐
│  React client            │ ────────────────────► │  Express API             │ ───► │  MongoDB  │
│  Redux Toolkit + RTKQ    │ ◄──────────────────── │  routes → controllers    │ ◄─── │ (Mongoose)│
└──────────────────────────┘                       └──────────────────────────┘      └───────────┘
```

**Server (`server/`)**
```
server.js          # app setup, CORS, route registration, DB connection
config/            # database connection, CORS options
middleware/        # verifyJWT – validates the Bearer token
routes/            # Users, Games, Baskets routers
controller/        # request handling and business logic
models/            # Mongoose schemas: User, Game, Basket
```

**Client (`client/src/`)**
```
app/               # Redux store and base RTK Query API (attaches the JWT automatically)
features/auth/     # login, register, auth slice, useAuth hook
features/games/    # games list, add / update / delete (admin)
features/basket/   # basket view and quantity controls
components/        # layout, header, home
```

## Data Model

| Model | Main fields |
|-------|-------------|
| **User** | `userName` (unique), `email`, `password` (bcrypt hash), `role` (`User` \| `Admin`) |
| **Game** | `code`, `name`, `quantity` (stock), `price`, `image` |
| **Basket** | `userId` → User, `games[]` (`gameId` → Game, `quantity`), `quantity`, `finalPrice` |

## API Overview

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/users/register` | Create an account | Public |
| POST | `/api/users/login` | Returns a JWT | Public |
| GET | `/api/games` | List all games | Public |
| GET | `/api/games/:id` | Get one game | Public |
| POST | `/api/games` | Add a game | Admin† |
| PUT | `/api/games/:id` | Update a game | Admin† |
| DELETE | `/api/games/:id` | Delete a game | Admin† |
| GET | `/api/baskets/:userId` | Get a user's basket | JWT† |
| POST | `/api/baskets` | Add a game to the basket | JWT |
| PUT | `/api/baskets` | Decrease a game's quantity | JWT |
| PUT | `/api/baskets/delGame` | Remove a game from the basket | JWT |
| DELETE | `/api/baskets/:id` | Delete a basket | JWT† |

† Currently restricted in the client UI; server-side role and ownership checks are on the [roadmap](#roadmap).

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) 18 or newer
- A MongoDB database: local ([Community Server](https://www.mongodb.com/try/download/community)) or [MongoDB Atlas](https://www.mongodb.com/atlas)

### 1. Clone
```bash
git clone https://github.com/sara-simi-git/Node-React-Project.git
cd Node-React-Project
```

### 2. Configure and run the server
Create `server/.env`:

```env
PORT=1111
DB_URI=mongodb://localhost:27017/toy-store
ACCESS_TOKEN_SECRET=<a long random string>
```

Generate a secret with:
```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Then:
```bash
cd server
npm install
npm run dev        # nodemon; use `npm start` for plain node
```

> The client calls the API at `http://localhost:1111` (set in `client/src/app/apiSlice.js`), so keep `PORT=1111` or update that file.

### 3. Run the client
```bash
cd client
npm install
npm start          # http://localhost:3000
```

### 4. Create an administrator
Registration always creates a regular user. To try the admin screens, register through the UI, then promote the account in MongoDB:

```js
// mongosh
db.users.updateOne({ userName: "<your user name>" }, { $set: { role: "Admin" } })
```

Log out and log in again so the new role is included in your token.

### 5. Add games
Sign in as an administrator and open **הוספת משחק**. The `image` field is the file name, without extension, of a picture in `client/public/` (for example `12` displays `12.png`).


## What This Project Demonstrates

- A REST API organized as routes, controllers, and models, with Mongoose schemas and relations (`ref` / `populate`)
- Authentication with bcrypt password hashing and JWT verification middleware
- Server-side basket totals, so prices are never trusted from the client
- Client state and data fetching with Redux Toolkit and RTK Query, including cache invalidation through tags and an automatic Authorization header
- A role-aware React interface (customer and administrator views)
