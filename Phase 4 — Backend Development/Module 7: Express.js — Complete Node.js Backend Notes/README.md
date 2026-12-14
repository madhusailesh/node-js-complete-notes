# Module 7: Express.js

## 1. What is Express.js?

**Express.js** is a lightweight and flexible web application framework built on top of Node.js.

It simplifies backend development by providing features for:

- Creating HTTP servers.
- Handling HTTP requests and responses.
- Defining API routes.
- Managing middleware.
- Handling errors.
- Serving static files.
- Building REST APIs.
- Organizing backend applications.

Node.js provides the runtime and built-in HTTP capabilities. Express provides a higher-level framework for building web applications and APIs.

### Why Do We Need Express?

In the previous module, we created REST APIs using the Node.js HTTP module.

Without Express:

```js
import http from "node:http";

const server = http.createServer((req, res) => {
  if (req.url === "/users" && req.method === "GET") {
    res.end("Users fetched");
  }
});

server.listen(4000);
```

With Express:

```js
import express from "express";

const app = express();

app.get("/users", (req, res) => {
  res.send("Users fetched");
});

app.listen(4000);
```

Express reduces repetitive code and provides a convenient routing and middleware system.

### Node.js vs Express.js

| Node.js | Express.js |
|---|---|
| JavaScript runtime | Web framework |
| Executes JavaScript outside the browser | Runs on Node.js |
| Provides built-in HTTP module | Uses Node.js HTTP capabilities |
| HTTP routing must be implemented manually | Provides routing |
| Middleware must be implemented manually | Provides middleware support |
| No framework installation required | Requires package installation |

**Important:** Express is not a replacement for Node.js. It is a framework that runs on Node.js.

---

## 2. Installing Express.js

First, create a project folder.

```bash
mkdir express-learning
cd express-learning
```

Initialize the Node.js project:

```bash
npm init -y
```

Install Express:

```bash
npm install express
```

Install Nodemon for development:

```bash
npm install -D nodemon
```

Nodemon automatically restarts the server when you modify project files.

### Configure package.json

Add these scripts:

```json
{
  "type": "module",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  }
}
```

The `"type": "module"` setting enables ES Module syntax in `.js` files.

### Run the Project

```bash
npm run dev
```

For production-style execution:

```bash
npm start
```

---

## 3. Creating an Express Server

The first step in an Express application is creating an Express application instance.

### Basic Server

Create `server.js`:

```js
import express from "express";

const app = express();

const PORT = 4000;

app.get("/", (req, res) => {
  res.send("Hello from Express.js");
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

Run:

```bash
npm run dev
```

Open:

```text
http://localhost:4000
```

Output:

```text
Hello from Express.js
```

### Understanding the Code

| Code | Explanation |
|---|---|
| `express()` | Creates an Express application |
| `app.get()` | Defines a GET route |
| `req` | Incoming request |
| `res` | Outgoing response |
| `app.listen()` | Starts the HTTP server |

### Important Express Methods

| Method | Purpose |
|---|---|
| `express()` | Creates application |
| `app.listen()` | Starts server |
| `app.use()` | Registers middleware |
| `app.get()` | Handles GET requests |
| `app.post()` | Handles POST requests |
| `app.put()` | Handles PUT requests |
| `app.patch()` | Handles PATCH requests |
| `app.delete()` | Handles DELETE requests |

---

## 4. Routing in Express

Routing means defining how an application responds to requests made to specific URLs and HTTP methods.

Express makes routing much easier than the built-in Node.js HTTP module.

### Basic Routing

```js
import express from "express";

const app = express();

app.get("/", (req, res) => {
  res.send("Home Page");
});

app.get("/about", (req, res) => {
  res.send("About Page");
});

app.get("/contact", (req, res) => {
  res.send("Contact Page");
});

app.listen(4000);
```

### HTTP Methods in Express

```js
app.get("/users", (req, res) => {
  res.send("Get users");
});

app.post("/users", (req, res) => {
  res.send("Create user");
});

app.put("/users/:id", (req, res) => {
  res.send("Replace user");
});

app.patch("/users/:id", (req, res) => {
  res.send("Update user");
});

app.delete("/users/:id", (req, res) => {
  res.send("Delete user");
});
```

### Route Method Comparison

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create resource |
| PUT | Replace resource |
| PATCH | Partially update resource |
| DELETE | Delete resource |

---

## 5. Route Parameters

Route parameters are dynamic values included directly in the URL path.

Example:

```text
/users/101
/users/102
/users/103
```

Here, `101`, `102`, and `103` are user IDs.

### Example

```js
app.get("/users/:id", (req, res) => {
  const userId = req.params.id;

  res.send(`User ID: ${userId}`);
});
```

Visit:

```text
http://localhost:4000/users/101
```

Output:

```text
User ID: 101
```

### Multiple Route Parameters

```js
app.get("/users/:userId/posts/:postId", (req, res) => {
  const { userId, postId } = req.params;

  res.json({
    userId,
    postId
  });
});
```

URL:

```text
/users/101/posts/501
```

Response:

```json
{
  "userId": "101",
  "postId": "501"
}
```

**Important:** Route parameter values are strings by default. Convert them when you need numeric values.

```js
const id = Number(req.params.id);
```

Validate the result before using it.

---

## 6. Query Parameters

Query parameters are values passed in the URL after the `?` symbol.

Example:

```text
/products?category=electronics&price=50000
```

Here:

- `category` = electronics
- `price` = 50000

### Accessing Query Parameters

Express provides `req.query`.

```js
app.get("/products", (req, res) => {
  const category = req.query.category;
  const price = req.query.price;

  res.json({
    category,
    price
  });
});
```

Request:

```text
GET /products?category=electronics&price=50000
```

Response:

```json
{
  "category": "electronics",
  "price": "50000"
}
```

### Destructuring Query Parameters

```js
app.get("/products", (req, res) => {
  const { category, price, search } = req.query;

  res.json({
    category,
    price,
    search
  });
});
```

### Real-World Use Cases

Query parameters are commonly used for:

- Searching.
- Filtering.
- Sorting.
- Pagination.
- Price ranges.

Example:

```text
/products?search=laptop&sort=price&page=1&limit=10
```

**Difference between Route Parameters and Query Parameters**

| Route Parameters | Query Parameters |
|---|---|
| Part of URL path | Part of query string |
| Accessed using `req.params` | Accessed using `req.query` |
| Often identify a resource | Often filter or customize results |
| `/users/101` | `/users?page=1` |

---

## 7. Request and Response Objects

Express provides request and response objects to handle HTTP communication.

### Request Object (req)

The request object contains information sent by the client.

Important properties:

| Property | Purpose |
|---|---|
| `req.params` | Route parameters |
| `req.query` | Query parameters |
| `req.body` | Parsed request body |
| `req.headers` | Request headers |
| `req.method` | HTTP method |
| `req.url` | Request URL |
| `req.path` | Request pathname |
| `req.ip` | Client IP address, depending on proxy configuration |

Example:

```js
app.get("/users/:id", (req, res) => {
  console.log(req.params);
  console.log(req.query);
  console.log(req.headers);
  console.log(req.method);

  res.send("Request information received");
});
```

### Response Object (res)

The response object is used to send information back to the client.

Important methods:

| Method | Purpose |
|---|---|
| `res.send()` | Sends a response |
| `res.json()` | Sends JSON |
| `res.status()` | Sets HTTP status code |
| `res.sendStatus()` | Sends a status code and its text |
| `res.redirect()` | Redirects the client |
| `res.set()` | Sets response headers |
| `res.cookie()` | Sets a cookie |
| `res.clearCookie()` | Clears a cookie |

Example:

```js
app.get("/users", (req, res) => {
  res.status(200).json({
    success: true,
    message: "Users fetched successfully"
  });
});
```

**Important:** Always finish a request with a response or pass control to the next middleware. Otherwise, the client may wait indefinitely.

---

## 8. Middleware

Middleware is one of the most important concepts in Express.js.

**Middleware is a function that executes during the request-response cycle.**

It has access to:

- Request object (`req`).
- Response object (`res`).
- Next function (`next`).

### Middleware Syntax

```js
function middleware(req, res, next) {
  // Perform some operation

  next();
}
```

### How Middleware Works

```text
        Client Request
               |
               v
       Middleware 1
               |
               v
       Middleware 2
               |
               v
           Route
               |
               v
       Controller
               |
               v
       Client Response
```

A middleware can:

1. Execute code.
2. Modify the request or response.
3. End the request-response cycle.
4. Call `next()` to pass control to the next middleware.
5. Pass an error to error-handling middleware using `next(error)`.

### Example: Simple Middleware

```js
import express from "express";

const app = express();

function logger(req, res, next) {
  console.log(`${req.method} ${req.url}`);

  next();
}

app.use(logger);

app.get("/", (req, res) => {
  res.send("Home Page");
});

app.listen(4000);
```

Every incoming request passes through the logger middleware.

### Why Middleware Is Important

Middleware is commonly used for:

- Authentication.
- Authorization.
- Logging.
- Request validation.
- Error handling.
- CORS.
- Parsing request bodies.
- Rate limiting.

---

## 9. Custom Middleware

Custom middleware is middleware that developers create according to application requirements.

### Example 1: Request Logger

```js
function requestLogger(req, res, next) {
  console.log({
    method: req.method,
    url: req.url,
    time: new Date().toISOString()
  });

  next();
}

app.use(requestLogger);
```

### Example 2: Authentication Middleware

```js
function authenticate(req, res, next) {
  const token = req.headers.authorization;

  if (!token) {
    return res.status(401).json({
      success: false,
      message: "Authentication required"
    });
  }

  // Token verification should happen here.

  next();
}

app.get("/dashboard", authenticate, (req, res) => {
  res.json({
    message: "Welcome to dashboard"
  });
});
```

This example only checks whether an authorization header exists. It is not complete authentication. A real application must verify the token, validate its signature and expiry, and establish the authenticated user identity.

### Example 3: Middleware with Request Modification

```js
function addUser(req, res, next) {
  req.user = {
    id: 101,
    name: "Madhu"
  };

  next();
}

app.get("/profile", addUser, (req, res) => {
  res.json(req.user);
});
```

The middleware adds information to the request object before the route handler executes.

---

## 10. Built-in Middleware

Express provides built-in middleware for common tasks.

### A. express.json()

Parses incoming JSON request bodies.

```js
app.use(express.json());
```

Example:

```js
app.post("/users", (req, res) => {
  console.log(req.body);

  res.json({
    message: "User received",
    user: req.body
  });
});
```

Without JSON parsing middleware, `req.body` will not automatically contain parsed JSON.

### B. express.urlencoded()

Parses URL-encoded form submissions.

```js
app.use(express.urlencoded({
  extended: true
}));
```

This is useful when receiving standard HTML form data.

### C. express.static()

Serves static files such as:

- Images.
- CSS files.
- JavaScript files.
- HTML files.
- Documents intended to be publicly accessible.

```js
app.use(express.static("public"));
```

If the folder contains:

```text
public/
  logo.png
  style.css
```

You can access:

```text
http://localhost:4000/logo.png
http://localhost:4000/style.css
```

### Common Built-in Middleware

| Middleware | Purpose |
|---|---|
| `express.json()` | Parse JSON |
| `express.urlencoded()` | Parse URL-encoded form data |
| `express.static()` | Serve static files |

---

## 11. Error-Handling Middleware

Error-handling middleware is used to handle errors that occur during request processing.

Unlike regular middleware, it has four parameters:

```js
function errorHandler(err, req, res, next) {
  // Handle error
}
```

### Example

```js
function errorHandler(err, req, res, next) {
  console.error(err);

  res.status(err.statusCode || 500).json({
    success: false,
    message: err.message || "Internal Server Error"
  });
}

app.use(errorHandler);
```

### Passing Errors to Middleware

```js
app.get("/users", (req, res, next) => {
  try {
    throw new Error("Something went wrong");
  } catch (error) {
    next(error);
  }
});
```

### Express 5 Async Error Handling

Express 5 automatically forwards rejected Promises and errors thrown by async route handlers to error-handling middleware.

```js
app.get("/users", async (req, res) => {
  const users = await getUsers();

  res.json(users);
});
```

If `getUsers()` rejects, Express 5 forwards the error automatically.

### Not Found Middleware

A 404 handler is different from an error handler. It handles requests that do not match any route.

Place it after your routes:

```js
app.use((req, res) => {
  res.status(404).json({
    success: false,
    message: "Route not found"
  });
});
```

### Correct Middleware Order

```js
app.use(express.json());

// Application routes
app.use("/api/users", userRoutes);

// 404 handler
app.use((req, res) => {
  res.status(404).json({
    message: "Route not found"
  });
});

// Error handler - must be last
app.use(errorHandler);
```

---

## 12. Express Router

Express Router allows us to organize routes into separate modules.

Instead of keeping every route inside `server.js`, we can create separate route files.

### Without Router

```js
app.get("/users", (req, res) => {
  res.send("Users");
});

app.get("/products", (req, res) => {
  res.send("Products");
});

app.get("/orders", (req, res) => {
  res.send("Orders");
});
```

As the application grows, this becomes difficult to maintain.

### With Router

Project structure:

```text
project/
│
├── server.js
│
└── routes/
    ├── userRoutes.js
    ├── productRoutes.js
    └── orderRoutes.js
```

### userRoutes.js

```js
import express from "express";

const router = express.Router();

router.get("/", (req, res) => {
  res.json({
    message: "All users"
  });
});

router.get("/:id", (req, res) => {
  res.json({
    message: "Single user",
    id: req.params.id
  });
});

router.post("/", (req, res) => {
  res.json({
    message: "User created"
  });
});

export default router;
```

### server.js

```js
import express from "express";
import userRoutes from "./routes/userRoutes.js";

const app = express();

app.use(express.json());

app.use("/api/users", userRoutes);

app.listen(4000);
```

Now the routes become:

```text
GET  /api/users
GET  /api/users/101
POST /api/users
```

**Important:** `express.Router()` creates a modular routing system that behaves like a small Express application.

---

## 13. Controllers

Controllers contain the logic that handles requests and generates responses.

Instead of writing business logic directly inside route files, we separate it into controller functions.

### Without Controllers

```js
app.get("/users", (req, res) => {
  const users = [
    { id: 1, name: "Madhu" }
  ];

  res.json(users);
});
```

### With Controllers

Project structure:

```text
project/
│
├── server.js
│
├── routes/
│   └── userRoutes.js
│
└── controllers/
    └── userController.js
```

### userController.js

```js
export const getUsers = (req, res) => {
  const users = [
    { id: 1, name: "Madhu" },
    { id: 2, name: "Rahul" }
  ];

  res.status(200).json({
    success: true,
    users
  });
};

export const getUserById = (req, res) => {
  const id = Number(req.params.id);

  res.json({
    message: "User fetched",
    id
  });
};
```

### userRoutes.js

```js
import express from "express";

import {
  getUsers,
  getUserById
} from "../controllers/userController.js";

const router = express.Router();

router.get("/", getUsers);
router.get("/:id", getUserById);

export default router;
```

### server.js

```js
import express from "express";
import userRoutes from "./routes/userRoutes.js";

const app = express();

app.use(express.json());

app.use("/api/users", userRoutes);

app.listen(4000);
```

### Why Use Controllers?

- Separates route definitions from request-handling logic.
- Makes code easier to maintain.
- Improves organization.
- Makes testing easier.
- Supports scalable application architecture.

---

## 14. MVC Architecture

MVC stands for:

- Model.
- View.
- Controller.

It is a software architectural pattern that separates application responsibilities.

### A. Model

The Model handles data and database-related operations.

Examples:

- User model.
- Product model.
- Order model.

In a MongoDB application, Mongoose models are commonly used for this purpose.

### B. View

The View represents the user interface.

Examples:

- HTML pages.
- EJS templates.
- Other server-rendered templates.

For a backend-only REST API, the frontend may be a separate React or Next.js application. In that case, the Express backend generally returns JSON rather than rendering views.

### C. Controller

The Controller receives requests, interacts with the model, and determines the response.

### MVC Workflow

```text
         Client Request
                |
                v
             ROUTER
                |
                v
           CONTROLLER
                |
                v
              MODEL
                |
                v
             DATABASE
                |
                v
              MODEL
                |
                v
           CONTROLLER
                |
                v
           JSON RESPONSE
                |
                v
              CLIENT
```

### Example MVC Project Structure

```text
backend/
│
├── config/
│   └── db.js
│
├── models/
│   └── userModel.js
│
├── controllers/
│   └── userController.js
│
├── routes/
│   └── userRoutes.js
│
├── middleware/
│   └── authMiddleware.js
│
├── utils/
│   └── errorHandler.js
│
├── server.js
│
└── package.json
```

### Important Distinction

MVC is an architectural pattern, not an Express feature.

Express provides the tools to implement MVC, but you decide how to organize your application.

---

## 15. Serving Static Files

Static files are files that the server sends to clients without generating their contents dynamically for each request.

Examples:

- Images.
- CSS.
- JavaScript.
- HTML.
- Public documents.

### Project Structure

```text
project/
│
├── server.js
│
└── public/
    ├── index.html
    ├── style.css
    └── logo.png
```

### server.js

```js
import express from "express";

const app = express();

app.use(express.static("public"));

app.listen(4000);
```

Open:

```text
http://localhost:4000/index.html
```

### Serving Files with a URL Prefix

```js
app.use("/static", express.static("public"));
```

Now:

```text
http://localhost:4000/static/logo.png
```

### Serving a Specific File

```js
app.get("/download", (req, res) => {
  res.download("./files/report.pdf");
});
```

`res.download()` sends a file as an attachment.

**Security:** Do not expose private documents or user uploads through a public static directory unless public access is intended.

---

## 16. CORS (Cross-Origin Resource Sharing)

CORS is a browser security mechanism that controls whether a webpage from one origin can access resources from another origin.

### What is an Origin?

An origin consists of:

1. Protocol.
2. Domain.
3. Port.

Example:

```text
Frontend: http://localhost:3000
Backend:  http://localhost:4000
```

These are different origins because their ports are different.

If your React or Next.js frontend sends requests to an Express backend, the browser may enforce CORS restrictions.

### Installing CORS

```bash
npm install cors
```

### Basic CORS Configuration

```js
import express from "express";
import cors from "cors";

const app = express();

app.use(cors());

app.listen(4000);
```

This allows cross-origin requests from any origin by default.

### Allowing a Specific Frontend Origin

```js
app.use(cors({
  origin: "http://localhost:3000"
}));
```

### Allowing Multiple Origins

```js
const allowedOrigins = [
  "http://localhost:3000",
  "https://example.com"
];

app.use(cors({
  origin: allowedOrigins
}));
```

### CORS with Credentials

If you need browser cookies or other credentials:

```js
app.use(cors({
  origin: "http://localhost:3000",
  credentials: true
}));
```

The frontend must also send credentials, for example:

```js
fetch("http://localhost:4000/api/users", {
  credentials: "include"
});
```

**Important:**

- When using credentials, the server cannot use `Access-Control-Allow-Origin: *`.
- CORS is not authentication.
- CORS does not prevent requests from tools such as Postman or curl.
- CORS is primarily enforced by browsers.

---

## 17. Serving JSON Responses

Express provides `res.json()` to send JSON responses.

### Example

```js
app.get("/api/user", (req, res) => {
  res.status(200).json({
    success: true,
    message: "User fetched successfully",
    user: {
      id: 101,
      name: "Madhu",
      role: "Developer"
    }
  });
});
```

### Example: POST Request

First, enable JSON parsing:

```js
app.use(express.json());
```

Then:

```js
app.post("/api/users", (req, res) => {
  const { name, email } = req.body;

  res.status(201).json({
    success: true,
    message: "User created",
    user: {
      name,
      email
    }
  });
});
```

Request body:

```json
{
  "name": "Madhu",
  "email": "madhu@example.com"
}
```

Response:

```json
{
  "success": true,
  "message": "User created",
  "user": {
    "name": "Madhu",
    "email": "madhu@example.com"
  }
}
```

---

## 18. REST API Development with Express

A REST API allows frontend applications to communicate with backend services using HTTP.

For example, a React frontend can call an Express API to retrieve user data from MongoDB.

### REST API Principles

1. Use resource-based URLs.
2. Use appropriate HTTP methods.
3. Return meaningful status codes.
4. Use JSON representations where appropriate.
5. Keep requests stateless at the application level.
6. Validate incoming data.

### Example User API

| Method | Endpoint | Operation |
|---|---|---|
| GET | `/api/users` | Get all users |
| GET | `/api/users/:id` | Get a user |
| POST | `/api/users` | Create user |
| PUT | `/api/users/:id` | Replace user |
| PATCH | `/api/users/:id` | Update user |
| DELETE | `/api/users/:id` | Delete user |

### Complete Mini REST API

For this example, data is stored in an array. It is not connected to a database.

```js
import express from "express";

const app = express();

app.use(express.json());

let users = [
  { id: 1, name: "Madhu", email: "madhu@example.com" },
  { id: 2, name: "Rahul", email: "rahul@example.com" }
];

// GET ALL USERS
app.get("/api/users", (req, res) => {
  res.status(200).json({
    success: true,
    users
  });
});

// GET SINGLE USER
app.get("/api/users/:id", (req, res) => {
  const id = Number(req.params.id);

  const user = users.find(user => user.id === id);

  if (!user) {
    return res.status(404).json({
      success: false,
      message: "User not found"
    });
  }

  res.status(200).json({
    success: true,
    user
  });
});

// CREATE USER
app.post("/api/users", (req, res) => {
  const { name, email } = req.body;

  if (
    typeof name !== "string" ||
    !name.trim() ||
    typeof email !== "string" ||
    !email.trim()
  ) {
    return res.status(400).json({
      success: false,
      message: "Valid name and email are required"
    });
  }

  const newUser = {
    id: Math.max(0, ...users.map(user => user.id)) + 1,
    name: name.trim(),
    email: email.trim()
  };

  users.push(newUser);

  res.status(201).json({
    success: true,
    user: newUser
  });
});

// UPDATE USER (PUT)
app.put("/api/users/:id", (req, res) => {
  const id = Number(req.params.id);

  const index = users.findIndex(user => user.id === id);

  if (index === -1) {
    return res.status(404).json({
      success: false,
      message: "User not found"
    });
  }

  const { name, email } = req.body;

  if (
    typeof name !== "string" ||
    !name.trim() ||
    typeof email !== "string" ||
    !email.trim()
  ) {
    return res.status(400).json({
      success: false,
      message: "Valid name and email are required"
    });
  }

  users[index] = {
    id,
    name: name.trim(),
    email: email.trim()
  };

  res.status(200).json({
    success: true,
    user: users[index]
  });
});

// PARTIAL UPDATE (PATCH)
app.patch("/api/users/:id", (req, res) => {
  const id = Number(req.params.id);

  const user = users.find(user => user.id === id);

  if (!user) {
    return res.status(404).json({
      success: false,
      message: "User not found"
    });
  }

  const allowedFields = ["name", "email"];
  const entries = Object.entries(req.body);

  if (
    entries.length === 0 ||
    entries.some(([key, value]) =>
      !allowedFields.includes(key) ||
      typeof value !== "string" ||
      !value.trim()
    )
  ) {
    return res.status(400).json({
      success: false,
      message: "Invalid update data"
    });
  }

  for (const [key, value] of entries) {
    user[key] = value.trim();
  }

  res.status(200).json({
    success: true,
    user
  });
});

// DELETE USER
app.delete("/api/users/:id", (req, res) => {
  const id = Number(req.params.id);

  const index = users.findIndex(user => user.id === id);

  if (index === -1) {
    return res.status(404).json({
      success: false,
      message: "User not found"
    });
  }

  const deletedUser = users.splice(index, 1)[0];

  res.status(200).json({
    success: true,
    message: "User deleted",
    user: deletedUser
  });
});

// 404 HANDLER
app.use((req, res) => {
  res.status(404).json({
    success: false,
    message: "Route not found"
  });
});

// ERROR HANDLER
app.use((err, req, res, next) => {
  console.error(err);

  res.status(err.status || 500).json({
    success: false,
    message: "Internal Server Error"
  });
});

app.listen(4000, () => {
  console.log("API running on port 4000");
});
```

### Testing with Postman

**1. Get all users**

```http
GET http://localhost:4000/api/users
```

**2. Get one user**

```http
GET http://localhost:4000/api/users/1
```

**3. Create user**

```http
POST http://localhost:4000/api/users
Content-Type: application/json
```

Body:

```json
{
  "name": "Amit",
  "email": "amit@example.com"
}
```

**4. Replace user**

```http
PUT http://localhost:4000/api/users/1
```

Body:

```json
{
  "name": "Madhu Sasamal",
  "email": "new@example.com"
}
```

**5. Update one field**

```http
PATCH http://localhost:4000/api/users/1
```

Body:

```json
{
  "name": "Madhu"
}
```

**6. Delete user**

```http
DELETE http://localhost:4000/api/users/1
```

---

## 19. Recommended Production Project Structure

As backend applications grow, keeping everything inside `server.js` becomes difficult.

A more organized MVC-style structure:

```text
backend/
│
├── config/
│   └── database.js
│
├── controllers/
│   ├── userController.js
│   └── productController.js
│
├── models/
│   ├── userModel.js
│   └── productModel.js
│
├── routes/
│   ├── userRoutes.js
│   └── productRoutes.js
│
├── middleware/
│   ├── authMiddleware.js
│   ├── errorMiddleware.js
│   └── notFoundMiddleware.js
│
├── services/
│   └── userService.js
│
├── utils/
│   └── ApiError.js
│
├── app.js
├── server.js
└── package.json
```

### Responsibilities

| Folder | Responsibility |
|---|---|
| config | Database and application configuration |
| controllers | Handle incoming requests |
| models | Database schemas and models |
| routes | Define API endpoints |
| middleware | Authentication, validation, logging, errors |
| services | Business logic |
| utils | Reusable helper functions |
| app.js | Configure Express application |
| server.js | Start the HTTP server |

**Note:** This is a recommended structure, not a mandatory Express convention. Small applications may use fewer folders.

---

## 20. Interview Questions and Answers

### Q1. What is Express.js?

Express.js is a lightweight Node.js web framework used to build web applications and REST APIs.

### Q2. Is Express.js built into Node.js?

No. Express is a third-party package installed through npm.

### Q3. What is middleware in Express?

Middleware is a function that executes during the request-response cycle and can access `req`, `res`, and `next`.

### Q4. What is next()?

`next()` passes control to the next middleware or route handler in the request-processing chain.

### Q5. What happens if we do not call next() or send a response?

The request may remain pending because no middleware has completed the request-response cycle.

### Q6. What is the difference between req.params and req.query?

`req.params` contains dynamic route values, while `req.query` contains URL query parameters.

### Q7. What is req.body?

It contains the parsed request body, provided suitable body-parsing middleware has been configured.

### Q8. What is express.json()?

It is built-in middleware that parses incoming JSON request bodies.

### Q9. What is express.urlencoded()?

It parses URL-encoded form request bodies.

### Q10. What is express.static()?

It is built-in middleware for serving static files such as images, CSS, JavaScript, and HTML.

### Q11. What is Express Router?

Express Router creates modular route handlers that can be mounted into an Express application.

### Q12. What is a controller?

A controller contains request-handling logic and sends an appropriate response.

### Q13. What is MVC architecture?

MVC is an architectural pattern that separates application responsibilities into Model, View, and Controller.

### Q14. What is error-handling middleware?

It is middleware with four parameters: `err`, `req`, `res`, and `next`. It handles errors in the application.

### Q15. What is CORS?

CORS is a browser-enforced mechanism that controls cross-origin access to server resources.

### Q16. Is CORS a security replacement for authentication?

No. CORS does not authenticate users or prevent non-browser clients from sending requests.

### Q17. What is the difference between app.use() and app.get()?

`app.use()` registers middleware, optionally under a path. `app.get()` registers a route handler for GET requests.

### Q18. What is the difference between send() and json()?

`res.send()` sends a response of various supported types. `res.json()` serializes a value as JSON and sets the appropriate content type.

### Q19. Does Express automatically handle asynchronous errors?

Express 5 automatically forwards rejected Promises from async route handlers and middleware to error-handling middleware. Express 4 generally requires explicit forwarding or a wrapper.

### Q20. Why should we separate routes and controllers?

It separates URL definitions from request-handling logic, making the code easier to maintain, test, and scale.

---

## 21. Practical Assignments

### Beginner Level

- [ ] Install Express.
- [ ] Create an Express server.
- [ ] Create Home, About, and Contact routes.
- [ ] Implement GET and POST methods.
- [ ] Access route parameters.
- [ ] Access query parameters.
- [ ] Return JSON responses.

### Intermediate Level

- [ ] Create custom logging middleware.
- [ ] Create authentication middleware.
- [ ] Use express.json().
- [ ] Serve static files.
- [ ] Create a separate Router file.
- [ ] Move route logic into controllers.
- [ ] Implement 404 and error-handling middleware.

### Advanced Level

- [ ] Build a complete CRUD REST API.
- [ ] Organize it using MVC.
- [ ] Connect MongoDB using Mongoose.
- [ ] Implement JWT authentication.
- [ ] Configure CORS for a frontend application.
- [ ] Add request validation.
- [ ] Add centralized error handling.

---

## 22. Final Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Express.js | Node.js web framework |
| `express()` | Creates Express application |
| `app.listen()` | Starts server |
| `app.get()` | GET route |
| `app.post()` | POST route |
| `req.params` | Route parameters |
| `req.query` | Query parameters |
| `req.body` | Parsed request body |
| `res.send()` | Sends response |
| `res.json()` | Sends JSON |
| `res.status()` | Sets HTTP status |
| `app.use()` | Registers middleware |
| `next()` | Passes control |
| Custom middleware | Developer-created middleware |
| `express.json()` | Parses JSON |
| `express.urlencoded()` | Parses form data |
| `express.static()` | Serves static files |
| Error middleware | Handles application errors |
| `express.Router()` | Modular routing |
| Controller | Handles request logic |
| Model | Handles data layer |
| MVC | Model-View-Controller |
| CORS | Controls browser cross-origin access |
| REST API | Resource-oriented API |

## 23. What You Must Understand Before Moving Ahead

You should be able to:

1. Create an Express server independently.
2. Build routes for all five HTTP methods.
3. Understand route parameters and query parameters.
4. Explain middleware and the `next()` function.
5. Create authentication and logging middleware.
6. Handle errors using centralized error middleware.
7. Organize routes and controllers separately.
8. Explain MVC architecture.
9. Configure CORS for React or Next.js.
10. Build a complete CRUD REST API.

**Recommended learning order:** First understand routing and request/response handling, then middleware, then Router and controllers, and finally MVC and complete REST API development.

**Next Module: Module 8 — MongoDB and Database Integration with Node.js.**