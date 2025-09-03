# MERN CRUD Backend with Authentication

This is a backend-only CRUD app built with Node.js, Express, and MongoDB. Authentication is required for all CRUD operations using JWT.

## Features
- User registration & login
- JWT authentication
- CRUD operations for items (only for logged-in users)

## Setup
1. Install dependencies:
   ```powershell
   npm install
   ```
2. Set up MongoDB and update `.env` if needed.
3. Start the server:
   ```powershell
   npm run dev
   ```

## API Endpoints
### Auth
- `POST /api/users/register` — Register new user
- `POST /api/users/login` — Login and get JWT

### Items (require JWT in `Authorization: Bearer <token>` header)
- `POST /api/items` — Create item
- `GET /api/items` — Get all items for user
- `GET /api/items/:id` — Get single item
- `PUT /api/items/:id` — Update item
- `DELETE /api/items/:id` — Delete item
