# ISM 210: Mobile-Based Technologies and Multimedia
## CA 1 - Question 2
**Student:** Amazing-grace Belo
**Course:** ISM 210

---

## Assignment Question

> Extend the above API functionality to perform database CRUD operations by connecting to MongoDB Atlas hosted in the cloud.
> - Host and deploy the resulting backend API.
> - Push your codes to GitHub.
> - Submit both the URL where your backend is hosted and the GitHub URL.

---

## How I Went About It

### 1. Project Setup

I created a Node.js project and initialized it using `npm init`. I then installed the required packages:
```bash
npm install express mongoose dotenv cors
```

- **Express.js** — the web application framework used in class for building the API
- **Mongoose** — the library for connecting to MongoDB, as suggested in the assignment hint
- **dotenv** — for storing the MongoDB Atlas connection string securely in a `.env` file

### 2. MongoDB Atlas Setup

I created a free MongoDB Atlas account and set up a free-tier cluster (M0). I then:

- Created a database user with read/write permissions
- Added `0.0.0.0/0` to the IP Access List to allow connections from any IP address (required for deployment)
- Obtained the connection string and stored it in a `.env` file

### 3. Extending the API with CRUD Operations

Starting from the Express.js API built in class, I extended it to include full CRUD (Create, Read, Update, Delete) operations that persist data to MongoDB Atlas.

I created a Mongoose schema and model for kittens with a `name` field, and added routes to create, read, update, and delete kitten entries.

### 4. API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/server/status` | Server status check |
| POST | `/api/submit-form/login` | Login endpoint |
| POST | `/api/kittens` | Create a new kitten entry |
| GET | `/api/kittens` | Retrieve all kitten entries |
| GET | `/api/kittens/:id` | Retrieve a single kitten by ID |
| PUT | `/api/kittens/:id` | Update a kitten by ID |
| DELETE | `/api/kittens/:id` | Delete a kitten by ID |

### 5. Testing with curl

I tested the API locally using curl commands:

**Create:**
```bash
curl -X POST http://localhost:3000/api/kittens -H "Content-Type: application/json" -d '{"name":"Fluffy"}'
```

**Read all:**
```bash
curl http://localhost:3000/api/kittens
```

**Read one:**
```bash
curl http://localhost:3000/api/kittens/<id>
```

**Update:**
```bash
curl -X PUT http://localhost:3000/api/kittens/<id> -H "Content-Type: application/json" -d '{"name":"Whiskers"}'
```

**Delete:**
```bash
curl -X DELETE http://localhost:3000/api/kittens/<id>
```

### 6. Deployment

Deployed API URL: https://pau-ism-210-asignment.onrender.com

GitHub URL: https://github.com/EriifeoluwaK/PAU-ISM-210-asignment
 

---

## Technologies Used

- Node.js
- Express.js
- MongoDB Atlas
- Mongoose