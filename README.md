# MyStore

A full-stack ecommerce application built with the MERN stack. It includes user accounts, a shopping cart, checkout, order confirmation, and profile pages.

## Features

- User sign up and login
- Product browsing
- Cart management and checkout
- Order success page
- Profile page
- Responsive layout with mobile bottom navigation

## Tech stack

**Client:** React, Vite, Tailwind CSS, React Router  
**Server:** Node.js, Express, MongoDB, Mongoose

## Run locally

### 1. Start the server

```bash
cd server
npm install
```

Create `server/.env` with your own values:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=use_a_long_random_secret
```

Then run:

```bash
npm run dev
```

### 2. Start the client

In another terminal:

```bash
cd client
npm install
```

Create `client/.env` and point it at the server:

```env
VITE_API_URL=http://localhost:5000
```

Then run:

```bash
npm run dev
```

The server requires a MongoDB database. Keep real connection strings and JWT secrets in local environment files; do not commit them.

## Ownership

This project is owned and deployed by [Archana](https://github.com/gitarchana77).
