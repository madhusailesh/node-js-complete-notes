# Module 5: HTTP Module in Node.js

## 1. Introduction to HTTP

### What is HTTP?

**HTTP (Hypertext Transfer Protocol)** is an application-layer protocol used for communication between clients and servers.

It defines how a client sends requests and how a server returns responses.

For example, when you open a website:

1. Your browser sends an HTTP request to a server.
2. The server receives and processes the request.
3. The server sends an HTTP response.
4. Your browser displays the returned content.

### Client and Server Architecture

```text
CLIENT (Browser / Frontend)
          |
          | HTTP Request
          |
          v
SERVER (Node.js Backend)
          |
          | Process Request
          |
          v
       DATABASE
          |
          | Return Data
          |
          v
SERVER (Node.js Backend)
          |
          | HTTP Response
          |
          v
CLIENT (Browser / Frontend)
```

### Example

When you visit:

```text
https://example.com/users
```

The browser might send:

```http
GET /users HTTP/1.1
Host: example.com
Accept: application/json
```

The server might respond:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message": "Users fetched successfully"
}
```

### HTTP vs HTTPS

| HTTP | HTTPS |
|---|---|
| Hypertext Transfer Protocol | HTTP Secure |
| Data is not encrypted by HTTP itself | HTTP communication is protected using TLS |
| Default port 80 | Default port 443 |
| Less secure for sensitive communication | Protects data in transit |

**Important:** HTTPS uses TLS to encrypt communication between the client and server.

---

## 2. Understanding the HTTP Module

Node.js provides a built-in `http` module that allows us to create HTTP servers and communicate using HTTP requests and responses.

No external installation is required.

### Importing HTTP

**ES Modules:**

```js
import http from "node:http";
```

**CommonJS:**

```js
const http = require("node:http");
```

### Important HTTP Methods

| Method | Purpose |
|---|---|
| `http.createServer()` | Creates an HTTP server |
| `server.listen()` | Starts listening for requests |
| `server.close()` | Stops the server |
| `http.request()` | Makes an HTTP request |
| `http.get()` | Makes an HTTP GET request |

---

## 3. Creating an HTTP Server

The `createServer()` method creates an HTTP server.

### Basic Syntax

```js
http.createServer((req, res) => {
  // Handle request
});
```

It accepts a callback function with two important parameters:

- `req`: Incoming request object.
- `res`: Outgoing response object.

### Example: Basic Server

Create `server.js`:

```js
import http from "node:http";

const server = http.createServer((req, res) => {
  res.end("Hello from Node.js server!");
});

server.listen(4000, () => {
  console.log("Server running on port 4000");
});
```

Run:

```bash
node server.js
```

Open:

```text
http://localhost:4000
```

Output:

```text
Hello from Node.js server!
```

### Understanding the Code

1. `http.createServer()` creates the server.
2. The callback executes whenever a request is received.
3. `req` contains incoming request information.
4. `res` is used to send a response.
5. `res.end()` finishes the response.
6. `server.listen(4000)` starts listening on port 4000.

---

## 4. Request and Response Objects

These are the two most important objects in the HTTP module.

### A. Request Object (req)

The request object contains information sent by the client.

Important properties:

| Property | Description |
|---|---|
| `req.url` | Requested URL path and query string |
| `req.method` | HTTP method |
| `req.headers` | Request headers |
| `req.httpVersion` | HTTP version |
| `req.socket` | Underlying network socket |

Example:

```js
import http from "node:http";

const server = http.createServer((req, res) => {
  console.log("URL:", req.url);
  console.log("Method:", req.method);
  console.log("Headers:", req.headers);
  console.log("HTTP Version:", req.httpVersion);

  res.end("Request received");
});

server.listen(4000);
```

When you visit:

```text
http://localhost:4000/users
```

You will see information about the incoming request in the terminal.

### B. Response Object (res)

The response object is used to send data back to the client.

Important methods and properties:

| Method / Property | Purpose |
|---|---|
| `res.write()` | Writes response data |
| `res.end()` | Finishes the response |
| `res.writeHead()` | Sets status code and headers |
| `res.setHeader()` | Sets an individual response header |
| `res.statusCode` | Sets the response status code |
| `res.headersSent` | Checks whether headers have been sent |

Example:

```js
const server = http.createServer((req, res) => {
  res.statusCode = 200;

  res.setHeader("Content-Type", "text/plain");

  res.write("Hello ");
  res.write("Developer");

  res.end();
});
```

Output:

```text
Hello Developer
```

**Important:** Once response headers are sent, you cannot change them. Also, call `res.end()` to complete the response.

---

## 5. HTTP Methods

HTTP methods define what action the client wants the server to perform.

The five commonly used methods in REST APIs are GET, POST, PUT, PATCH, and DELETE.

### A. GET

GET is used to retrieve data from the server.

Example:

```http
GET /users
```

Node.js implementation:

```js
if (req.method === "GET") {
  res.end("Fetching all users");
}
```

Use cases:

- Fetch all users.
- Get a user by ID.
- Retrieve products.
- Get dashboard information.

### B. POST

POST is generally used to create a new resource.

Example:

```http
POST /users
```

Node.js implementation:

```js
if (req.method === "POST") {
  res.end("Creating a new user");
}
```

Use cases:

- User registration.
- Login requests.
- Creating products.
- Submitting forms.

### C. PUT

PUT is generally used to replace an existing resource with a new representation.

Example:

```http
PUT /users/101
```

Use case:

Updating a user's complete profile.

### D. PATCH

PATCH is used to partially update an existing resource.

Example:

```http
PATCH /users/101
```

Use case:

Updating only a user's email address.

### E. DELETE

DELETE is used to remove a resource.

Example:

```http
DELETE /users/101
```

Use case:

Deleting a user account.

### HTTP Methods Comparison

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve | Get users |
| POST | Create | Register user |
| PUT | Replace | Replace user profile |
| PATCH | Partial update | Update user email |
| DELETE | Remove | Delete user |

**Interview point:** GET is defined as a safe method, while PUT and DELETE are idempotent. POST is not generally idempotent. PATCH is not necessarily idempotent.

Idempotent means that repeating the same request produces the same intended server state as making it once.

---

## 6. HTTP Status Codes

HTTP status codes tell the client what happened when the server processed a request.

They are divided into five categories.

| Category | Range | Meaning |
|---|---|---|
| 1xx | 100–199 | Informational |
| 2xx | 200–299 | Success |
| 3xx | 300–399 | Redirection |
| 4xx | 400–499 | Client error |
| 5xx | 500–599 | Server error |

### Important Status Codes

| Status | Name | Meaning |
|---|---|---|
| 200 | OK | Request successful |
| 201 | Created | Resource created |
| 202 | Accepted | Request accepted for processing |
| 204 | No Content | Successful request with no response body |
| 301 | Moved Permanently | Permanent redirect |
| 302 | Found | Temporary redirect |
| 304 | Not Modified | Cached representation can be reused |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication is required or failed |
| 403 | Forbidden | Access is not permitted |
| 404 | Not Found | Resource not found |
| 405 | Method Not Allowed | HTTP method not supported for the resource |
| 409 | Conflict | Request conflicts with current resource state |
| 422 | Unprocessable Content | Request content cannot be processed |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server error |
| 502 | Bad Gateway | Invalid response from upstream server |
| 503 | Service Unavailable | Server temporarily unavailable |

### Setting Status Codes in Node.js

```js
const server = http.createServer((req, res) => {
  res.statusCode = 404;
  res.end("Page not found");
});
```

Another way:

```js
res.writeHead(200, {
  "Content-Type": "text/plain"
});

res.end("Success");
```

**Interview question:** What is the difference between 401 and 403?

- 401: The request lacks valid authentication credentials.
- 403: The server understands the request but refuses to authorize it.

---

## 7. HTTP Headers

Headers carry additional information about an HTTP request or response.

They describe details such as content type, authentication, caching, and accepted formats.

### Request Headers

Sent by the client.

Example:

```http
GET /users HTTP/1.1
Host: localhost:4000
Accept: application/json
Authorization: Bearer token123
```

### Response Headers

Sent by the server.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store
```

### Reading Request Headers

```js
const server = http.createServer((req, res) => {
  console.log(req.headers);

  console.log(req.headers["content-type"]);
  console.log(req.headers["authorization"]);

  res.end("Headers received");
});
```

### Setting Response Headers

```js
res.setHeader("Content-Type", "application/json");

res.setHeader("Cache-Control", "no-store");

res.end(JSON.stringify({
  message: "Success"
}));
```

### Common Headers

| Header | Purpose |
|---|---|
| `Content-Type` | Describes the body format |
| `Accept` | Describes acceptable response formats |
| `Authorization` | Sends authentication credentials |
| `Content-Length` | Indicates body size in bytes |
| `Cache-Control` | Defines caching behaviour |
| `Origin` | Identifies the origin of a request |
| `Access-Control-Allow-Origin` | Controls permitted browser origins for CORS |

**Important:** CORS is enforced by browsers. Setting CORS response headers is part of configuring browser access; it is not authentication or authorization.

---

## 8. Query Parameters

Query parameters are values passed through the URL after the `?` symbol.

Example:

```text
http://localhost:4000/users?name=Madhu&age=22
```

Here:

- `name` = Madhu
- `age` = 22

Multiple query parameters are separated using `&`.

### Accessing Query Parameters

Node.js provides the `URL` class for parsing URLs.

```js
import http from "node:http";

const server = http.createServer((req, res) => {
  const url = new URL(req.url, `http://${req.headers.host}`);

  const name = url.searchParams.get("name");
  const age = url.searchParams.get("age");

  res.end(`Name: ${name}, Age: ${age}`);
});

server.listen(4000);
```

Visit:

```text
http://localhost:4000/users?name=Madhu&age=22
```

Output:

```text
Name: Madhu, Age: 22
```

### Useful URLSearchParams Methods

| Method | Purpose |
|---|---|
| `get()` | Get a parameter |
| `getAll()` | Get all values for a parameter |
| `has()` | Check whether a parameter exists |
| `set()` | Set a parameter |
| `append()` | Add another value |
| `delete()` | Delete a parameter |

**Important:** Query parameters are commonly used for filtering, searching, sorting, and pagination.

---

## 9. URL Routing

Routing means deciding what action the server should perform based on the requested URL and HTTP method.

Unlike Express, Node.js's basic HTTP module does not provide a built-in routing system. We implement routing manually.

### Example: Basic Routing

```js
import http from "node:http";

const server = http.createServer((req, res) => {
  if (req.url === "/" && req.method === "GET") {
    res.end("Home Page");
  }

  else if (req.url === "/about" && req.method === "GET") {
    res.end("About Page");
  }

  else if (req.url === "/users" && req.method === "GET") {
    res.end("Users Page");
  }

  else {
    res.statusCode = 404;
    res.end("Route Not Found");
  }
});

server.listen(4000);
```

### Dynamic Routing

Suppose we want to access:

```text
/users/101
/users/102
/users/103
```

We can extract the ID using URL path segments.

```js
const url = new URL(req.url, `http://${req.headers.host}`);

const segments = url.pathname.split("/").filter(Boolean);

if (
  segments[0] === "users" &&
  segments.length === 2 &&
  req.method === "GET"
) {
  const userId = segments[1];

  res.end(`User ID: ${userId}`);
}
```

This extracts the dynamic user ID from the URL.

---

## 10. Request Body Parsing

When a client sends data using POST, PUT, or PATCH, that data is generally sent in the HTTP request body.

Example JSON request:

```http
POST /users HTTP/1.1
Content-Type: application/json

{
  "name": "Madhu",
  "email": "madhu@example.com"
}
```

Unlike Express's `express.json()` middleware, Node.js's built-in HTTP module does not automatically parse JSON request bodies.

The request body arrives as a stream of data chunks.

### Understanding Data Events

The request object is a readable stream.

Important events:

- `data`: Triggered when a data chunk arrives.
- `end`: Triggered when all request data has been received.
- `error`: Triggered when a stream error occurs.

### Example: Reading Request Body

```js
import http from "node:http";

const server = http.createServer((req, res) => {
  let body = "";

  req.on("data", (chunk) => {
    body += chunk;
  });

  req.on("end", () => {
    console.log(body);

    res.end("Request body received");
  });
});

server.listen(4000);
```

### Parsing JSON Request Body

```js
import http from "node:http";

const server = http.createServer((req, res) => {
  let body = "";

  req.on("data", (chunk) => {
    body += chunk;
  });

  req.on("end", () => {
    try {
      const user = JSON.parse(body);

      console.log(user);

      res.end("User data received");
    } catch {
      res.statusCode = 400;
      res.end("Invalid JSON");
    }
  });
});

server.listen(4000);
```

**Important:** In production, do not accumulate unlimited request data in memory. Apply body-size limits, validate content types, and handle stream errors.

---

## 11. Sending JSON Responses

REST APIs generally return JSON data instead of plain text or HTML.

### Example

```js
import http from "node:http";

const server = http.createServer((req, res) => {
  res.writeHead(200, {
    "Content-Type": "application/json"
  });

  res.end(JSON.stringify({
    success: true,
    message: "Data fetched successfully",
    user: {
      id: 101,
      name: "Madhu"
    }
  }));
});

server.listen(4000);
```

### Understanding JSON.stringify()

JavaScript objects cannot be directly sent as HTTP response text.

`JSON.stringify()` converts a JavaScript value into a JSON string.

```js
const user = {
  name: "Madhu",
  age: 22
};

const jsonData = JSON.stringify(user);
```

### Reusable JSON Response Function

```js
function sendJSON(res, statusCode, data) {
  res.writeHead(statusCode, {
    "Content-Type": "application/json; charset=utf-8"
  });

  res.end(JSON.stringify(data));
}
```

Usage:

```js
sendJSON(res, 200, {
  message: "Success"
});
```

---

## 12. Building REST APIs Without Express

Now combine everything you have learned to build a small REST API using only Node.js's built-in HTTP module.

### What is REST?

**REST (Representational State Transfer)** is an architectural style for designing networked applications.

A REST-style API generally:

- Uses HTTP methods to represent operations.
- Uses resource-based URLs.
- Sends and receives representations, commonly JSON.
- Uses HTTP status codes.
- Keeps each request independent of previous requests at the application level (statelessness).

### Example API Endpoints

| Method | Endpoint | Operation |
|---|---|---|
| GET | `/users` | Get all users |
| GET | `/users/:id` | Get one user |
| POST | `/users` | Create a user |
| PUT | `/users/:id` | Replace a user |
| PATCH | `/users/:id` | Partially update a user |
| DELETE | `/users/:id` | Delete a user |

### Project Structure

```text
node-rest-api/
│
├── server.js
│
└── package.json
```

### Complete REST API Code

Create `server.js`:

```js
import http from "node:http";

let users = [
  {
    id: 1,
    name: "Madhu",
    email: "madhu@example.com"
  },
  {
    id: 2,
    name: "Rahul",
    email: "rahul@example.com"
  }
];

function sendJSON(res, statusCode, data) {
  res.writeHead(statusCode, {
    "Content-Type": "application/json; charset=utf-8"
  });

  res.end(JSON.stringify(data));
}

async function getRequestBody(req) {
  let body = "";

  for await (const chunk of req) {
    body += chunk;

    if (body.length > 1_000_000) {
      const error = new Error("Request body too large");
      error.statusCode = 413;
      throw error;
    }
  }

  try {
    return JSON.parse(body);
  } catch {
    const error = new Error("Invalid JSON body");
    error.statusCode = 400;
    throw error;
  }
}

const server = http.createServer(async (req, res) => {
  const url = new URL(
    req.url,
    `http://${req.headers.host || "localhost"}`
  );

  const pathname = url.pathname;
  const method = req.method;

  // GET ALL USERS
  if (pathname === "/users" && method === "GET") {
    return sendJSON(res, 200, {
      success: true,
      users
    });
  }

  // CREATE USER
  if (pathname === "/users" && method === "POST") {
    try {
      const body = await getRequestBody(req);

      if (
        typeof body.name !== "string" ||
        !body.name.trim() ||
        typeof body.email !== "string" ||
        !body.email.trim()
      ) {
        return sendJSON(res, 400, {
          success: false,
          message: "Name and email are required"
        });
      }

      const newUser = {
        id: Math.max(0, ...users.map(user => user.id)) + 1,
        name: body.name.trim(),
        email: body.email.trim()
      };

      users.push(newUser);

      return sendJSON(res, 201, {
        success: true,
        message: "User created",
        user: newUser
      });
    } catch (error) {
      return sendJSON(res, error.statusCode || 400, {
        success: false,
        message: error.message
      });
    }
  }

  // MATCH /users/:id
  const match = pathname.match(/^\/users\/(\d+)$/);

  if (match) {
    const id = Number(match[1]);
    const userIndex = users.findIndex(user => user.id === id);

    if (userIndex === -1) {
      return sendJSON(res, 404, {
        success: false,
        message: "User not found"
      });
    }

    // GET SINGLE USER
    if (method === "GET") {
      return sendJSON(res, 200, {
        success: true,
        user: users[userIndex]
      });
    }

    // PUT: REPLACE USER
    if (method === "PUT") {
      try {
        const body = await getRequestBody(req);

        if (
          typeof body.name !== "string" ||
          !body.name.trim() ||
          typeof body.email !== "string" ||
          !body.email.trim()
        ) {
          return sendJSON(res, 400, {
            success: false,
            message: "Name and email are required"
          });
        }

        users[userIndex] = {
          id,
          name: body.name.trim(),
          email: body.email.trim()
        };

        return sendJSON(res, 200, {
          success: true,
          message: "User replaced",
          user: users[userIndex]
        });
      } catch (error) {
        return sendJSON(res, error.statusCode || 400, {
          success: false,
          message: error.message
        });
      }
    }

    // PATCH: PARTIAL UPDATE
    if (method === "PATCH") {
      try {
        const body = await getRequestBody(req);

        const allowedFields = ["name", "email"];

        for (const key of Object.keys(body)) {
          if (!allowedFields.includes(key)) {
            return sendJSON(res, 400, {
              success: false,
              message: `Invalid field: ${key}`
            });
          }

          if (
            typeof body[key] !== "string" ||
            !body[key].trim()
          ) {
            return sendJSON(res, 400, {
              success: false,
              message: `Invalid value for ${key}`
            });
          }
        }

        users[userIndex] = {
          ...users[userIndex],
          ...Object.fromEntries(
            Object.entries(body).map(([key, value]) => [
              key,
              value.trim()
            ])
          )
        };

        return sendJSON(res, 200, {
          success: true,
          message: "User updated",
          user: users[userIndex]
        });
      } catch (error) {
        return sendJSON(res, error.statusCode || 400, {
          success: false,
          message: error.message
        });
      }
    }

    // DELETE USER
    if (method === "DELETE") {
      const deletedUser = users[userIndex];

      users.splice(userIndex, 1);

      return sendJSON(res, 200, {
        success: true,
        message: "User deleted",
        user: deletedUser
      });
    }

    return sendJSON(res, 405, {
      success: false,
      message: "Method not allowed"
    });
  }

  // UNKNOWN ROUTE
  return sendJSON(res, 404, {
    success: false,
    message: "Route not found"
  });
});

server.listen(4000, () => {
  console.log("REST API running at http://localhost:4000");
});
```

### Testing the API

You can use Postman, Thunder Client, or `curl`.

**1. Get all users**

```http
GET http://localhost:4000/users
```

**2. Get one user**

```http
GET http://localhost:4000/users/1
```

**3. Create a user**

```http
POST http://localhost:4000/users
Content-Type: application/json
```

Body:

```json
{
  "name": "Amit",
  "email": "amit@example.com"
}
```

**4. Replace a user**

```http
PUT http://localhost:4000/users/1
```

Body:

```json
{
  "name": "Madhu Sasamal",
  "email": "new@example.com"
}
```

**5. Partially update a user**

```http
PATCH http://localhost:4000/users/1
```

Body:

```json
{
  "name": "Madhu"
}
```

**6. Delete a user**

```http
DELETE http://localhost:4000/users/1
```

### Important Project Limitations

This is a learning project, not production-ready code.

- Data is stored in an array, so it disappears when the server restarts.
- There is no database connection.
- Authentication and authorization are not implemented.
- Input validation is basic.
- There is no rate limiting or request timeout policy.
- The body parser is limited to approximately 1 MB.
- CORS is not configured.

For production, add proper validation, database persistence, authentication, security controls, and robust error handling.

---

## 13. How Express Simplifies Node.js HTTP

You have now seen how much manual code is required to build a simple API using the native HTTP module.

Express simplifies this process.

### Without Express

```js
import http from "node:http";

const server = http.createServer((req, res) => {
  if (req.url === "/users" && req.method === "GET") {
    res.end("Users");
  }
});

server.listen(4000);
```

### With Express

```js
import express from "express";

const app = express();

app.use(express.json());

app.get("/users", (req, res) => {
  res.json({
    message: "Users fetched"
  });
});

app.listen(4000);
```

### Comparison

| Feature | HTTP Module | Express |
|---|---|---|
| Server creation | Built-in | Uses Node HTTP internally |
| Routing | Manual | Built-in routing |
| JSON parsing | Manual | Middleware |
| Middleware | Manual implementation | Middleware system |
| Request handling | More code | Less code |
| Installation | No installation | External package |

**Important:** Express does not replace Node.js HTTP. Express is a framework built on top of Node.js's HTTP capabilities.

---

## 14. Interview Questions and Answers

### Q1. What is HTTP?

HTTP is an application-layer protocol that defines communication between clients and servers through requests and responses.

### Q2. What is the Node.js HTTP module?

It is a built-in module that allows developers to create HTTP servers and make HTTP requests.

### Q3. What is createServer()?

It creates an HTTP server and accepts a request listener that handles incoming requests.

### Q4. What is the difference between req and res?

`req` contains information received from the client. `res` is used to send a response back to the client.

### Q5. What is the difference between GET and POST?

GET is generally used to retrieve resources, while POST is generally used to create resources or submit data for processing.

### Q6. What is the difference between PUT and PATCH?

PUT generally replaces a resource, whereas PATCH partially updates it.

### Q7. What is an HTTP status code?

It is a three-digit code that communicates the result of an HTTP request.

### Q8. What is the difference between 200 and 201?

200 indicates success. 201 indicates that a resource has been created.

### Q9. What is the difference between 401 and 403?

401 indicates missing or invalid authentication credentials. 403 means the server refuses access to the requested resource.

### Q10. What are HTTP headers?

Headers carry metadata about requests and responses, such as content type, authorization, and caching instructions.

### Q11. What are query parameters?

They are key-value pairs included in the URL after `?`, commonly used for filtering, sorting, and searching.

### Q12. What is routing?

Routing determines how a server handles requests based on the URL and HTTP method.

### Q13. How do you read a POST request body in Node.js?

The request is a readable stream. You can collect its chunks using the `data` event and process them after the `end` event.

### Q14. Why do we use JSON.stringify()?

It converts JavaScript objects into JSON strings that can be transmitted in HTTP responses.

### Q15. What is a REST API?

A REST API is an API designed around REST architectural principles, commonly using HTTP methods and resource-based URLs.

### Q16. Is Express part of Node.js?

No. Express is a third-party web framework built on Node.js.

### Q17. Is Node.js single-threaded?

JavaScript application code generally runs on a main thread in a Node.js process by default, but Node.js also uses underlying runtime facilities and additional threads for certain operations.

### Q18. What does res.end() do?

It signals that the response is complete and optionally sends the final response data.

---

## 15. Practical Assignments

### Beginner Level

- [ ] Create a basic HTTP server.
- [ ] Display a different response for `/`, `/about`, and `/contact`.
- [ ] Print request method and URL in the terminal.
- [ ] Return a JSON response.
- [ ] Implement a 404 response.

### Intermediate Level

- [ ] Implement GET and POST routes.
- [ ] Read query parameters.
- [ ] Parse JSON request bodies.
- [ ] Implement PUT and PATCH.
- [ ] Implement DELETE.
- [ ] Build a simple REST API using an array.

### Advanced Level

- [ ] Build a complete CRUD REST API.
- [ ] Connect the API to MongoDB.
- [ ] Implement request validation.
- [ ] Add authentication.
- [ ] Add CORS handling.
- [ ] Add pagination, filtering, and sorting.

---

## 16. Final Revision Cheat Sheet

| Concept | Remember |
|---|---|
| HTTP | Client-server communication protocol |
| `createServer()` | Creates HTTP server |
| `req` | Incoming request |
| `res` | Outgoing response |
| GET | Retrieve resource |
| POST | Create or submit |
| PUT | Replace resource |
| PATCH | Partially update |
| DELETE | Remove resource |
| Status codes | Communicate request result |
| Headers | Request/response metadata |
| Query parameters | URL-based input |
| Routing | Match URL and HTTP method |
| JSON.parse() | Convert JSON text to JavaScript value |
| JSON.stringify() | Convert JavaScript value to JSON text |
| REST | Resource-oriented API architectural style |
| Express | Framework built on Node.js HTTP |

**Module completion goal:** You should be able to create a Node.js HTTP server, understand incoming requests, send proper responses, and build a basic CRUD REST API without Express.

**Next Module: Module 6 — Events and EventEmitter in Node.js.**