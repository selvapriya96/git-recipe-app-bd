# 🍳 Recipe Management API

A RESTful API built using Node.js, Express.js, and MongoDB (Mongoose) to perform CRUD operations on recipes.

## 📂 Project Structure
- **models/** – Mongoose schemas
- **controllers/** – Business logic
- **routes/** – API routes
- **config/** – Database connection
- **server.js** – Entry point

## ⚙️ Setup Instructions
1. Clone the repository
2. Run `npm install`
3. Create `.env` file with MongoDB URI
4. Run `npm start`
5. Test using Postman

##  API Endpoints
| Method | Route | Description |

| POST | /api/recipes | Create a new recipe |
| GET | /api/recipes | Retrieve all recipes |
| GET | /api/recipes/:id | Retrieve a recipe by ID |
| PUT | /api/recipes/:id | Update a recipe |
| DELETE | /api/recipes/:id | Delete a recipe |
