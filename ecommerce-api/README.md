# E-commerce REST API

A backend REST API for an e-commerce system, built with **Node.js**, **Express.js**, and **Neon PostgreSQL**, tested with **Postman**. This project fulfills the requirements of Practical Training Module 2 (Batman Technology, Amman).

## Tech Stack

- Node.js + Express.js
- Neon PostgreSQL (via the `pg` package)
- dotenv for environment configuration
- cors for cross-origin requests
- bcryptjs for password hashing
- nodemon for local development

## Project Structure

```
ecommerce-api/
├── src/
│   ├── config/
│   │   └── database.js        # Neon PostgreSQL connection pool
│   ├── controllers/
│   │   ├── productsController.js
│   │   ├── categoriesController.js
│   │   └── usersController.js
│   ├── routes/
│   │   ├── productsRoutes.js
│   │   ├── categoriesRoutes.js
│   │   └── usersRoutes.js
│   ├── middleware/
│   │   └── errorHandler.js     # 404 + global error handler
│   ├── app.js                  # Express app, middleware, route registration
│   └── server.js               # Entry point, starts the HTTP server
├── schema.sql                  # Reference table definitions
├── .env.example                # Template for environment variables
├── .gitignore
├── package.json
└── README.md
```

## Setup Instructions

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Copy the example file and fill in your real Neon connection string:

```bash
cp .env.example .env
```

Edit `.env`:

```
PORT=3000
DATABASE_URL=postgresql://username:password@host/database?sslmode=require
```

> **Never commit `.env`.** It is already excluded via `.gitignore`. Only `.env.example` (with no real credentials) should be shared or pushed to GitHub.

### 3. Prepare the database

If the `users`, `categories`, and `products` tables from the previous Neon assignment already exist, you can skip this step. Otherwise, run `schema.sql` against your Neon database (e.g. via the Neon SQL editor or `psql`).

### 4. Run the project

```bash
npm run dev     # starts with nodemon (auto-restarts on file changes)
# or
npm start        # starts with plain node
```

Expected result: the terminal prints `Server is running on port 3000`. Visiting `GET http://localhost:3000` should return:

```json
{ "success": true, "message": "E-commerce API is running" }
```

## Environment Variables

| Variable       | Description                                  |
|----------------|-----------------------------------------------|
| `PORT`         | Port the server listens on (default: 3000)    |
| `DATABASE_URL` | Neon PostgreSQL connection string             |

## API Endpoints

All responses follow a consistent JSON shape:

```json
{ "success": true, "message": "optional", "data": {}, "count": 0 }
```

### Products

| Method | Path                          | Description              | Success Status |
|--------|--------------------------------|---------------------------|-----------------|
| GET    | `/api/products`               | List all products         | 200             |
| GET    | `/api/products/:id`           | Get a single product      | 200             |
| POST   | `/api/products`               | Create a product          | 201             |
| PUT    | `/api/products/:id`           | Update a product          | 200             |
| PATCH  | `/api/products/:id/deactivate`| Deactivate a product       | 200             |
| DELETE | `/api/products/:id`           | Delete a product           | 200             |

**POST/PUT body:**
```json
{
  "category_id": 1,
  "name": "Wireless Mouse",
  "description": "Rechargeable wireless mouse",
  "price": 18.5,
  "stock_quantity": 20,
  "sku": "MOUSE-001"
}
```

### Categories

| Method | Path                     | Description           | Success Status |
|--------|---------------------------|-------------------------|-----------------|
| GET    | `/api/categories`         | List all categories     | 200             |
| GET    | `/api/categories/:id`     | Get a single category   | 200             |
| POST   | `/api/categories`         | Create a category       | 201             |
| PUT    | `/api/categories/:id`     | Update a category       | 200             |
| DELETE | `/api/categories/:id`     | Delete a category       | 200             |

**POST/PUT body:**
```json
{ "name": "Electronics", "description": "Electronic devices and accessories" }
```

### Users

| Method | Path                      | Description                   | Success Status |
|--------|----------------------------|---------------------------------|-----------------|
| GET    | `/api/users`               | List all users                  | 200             |
| GET    | `/api/users/:id`           | Get a single user                | 200             |
| POST   | `/api/users`               | Create a user                    | 201             |
| PATCH  | `/api/users/:id/status`    | Activate or deactivate a user    | 200             |

**POST body:**
```json
{ "full_name": "Jane Doe", "email": "jane@example.com", "password": "secret123" }
```

**PATCH `/status` body:**
```json
{ "is_active": false }
```

> Passwords are hashed with bcrypt before storage and are never returned in API responses.

## HTTP Status Codes Used

| Code | Meaning        | Used When                                            |
|------|-----------------|-------------------------------------------------------|
| 200  | OK              | Successful read, update, deactivate, or delete         |
| 201  | Created         | A new record was successfully created                 |
| 400  | Bad Request     | Required fields missing or invalid (price, stock, id) |
| 404  | Not Found       | Record or route does not exist                        |
| 409  | Conflict        | Duplicate SKU, email, or category name                |
| 500  | Internal Error  | Unexpected server/database failure                     |

## Security Notes

- All SQL queries use parameterized placeholders (`$1`, `$2`, ...) — no string concatenation of user input.
- `.env` is gitignored; only `.env.example` (no real credentials) is committed.
- Products are **deactivated** (`is_active = false`) rather than deleted by default, to preserve historical order references. A hard `DELETE` endpoint is also provided but will be blocked (409) if the product is referenced by existing orders.
- User passwords are hashed with bcrypt; only `id`, `full_name`, `email`, `is_active`, and timestamps are ever returned.

## Testing with Postman

A ready-to-import Postman Collection (`Ecommerce-API.postman_collection.json`) and Environment (`Ecommerce-API.postman_environment.json`) are included, covering all 16 mandatory test cases from the training guide (success and failure paths for products, categories, and users).

To import:
1. Open Postman → **Import** → select both JSON files.
2. Select the **Ecommerce API - Local** environment.
3. Update the `baseUrl` variable if your server runs on a different port.
4. Run requests individually, or use the collection **Runner** to execute all tests at once.
