# Module 13: Professional API Development

A comprehensive practical guide to building **production-ready REST APIs using Node.js, Express, MongoDB, Redis, and third-party services**.

## Module Overview

In real-world applications, creating CRUD APIs is not enough. A professional backend must also handle validation, errors, logging, documentation, file storage, payments, background jobs, caching, and external integrations.

By the end of this module, you should be able to design and build scalable, maintainable, and production-ready APIs.

### Topics Covered

1. REST API best practices
2. API versioning
3. Centralized error handling
4. Request validation with Zod and Joi
5. Logging with Winston and Pino
6. API documentation with Swagger
7. File uploads with Multer
8. Cloudinary and Amazon S3
9. Email integration with Nodemailer
10. Payment gateway integration
11. Background jobs
12. Queues with BullMQ and Redis
13. Caching with Redis
14. Cron jobs
15. Webhooks

---

# 1. REST API Best Practices

## What is a REST API?

REST stands for Representational State Transfer.

It is an architectural style used to design APIs that allow clients and servers to communicate using HTTP.

Example:

A frontend application wants to retrieve users from a backend.

```text
Frontend (React / Next.js)
          |
          | HTTP Request
          v
Node.js + Express API
          |
          v
       MongoDB
          |
          v
    HTTP Response
          |
          v
Frontend receives JSON
```

## 1.1 Use Proper HTTP Methods

HTTP methods describe the operation a client wants to perform.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | Get all users |
| POST | Create data | Create a user |
| PUT | Replace a resource | Replace user details |
| PATCH | Partially update data | Update username |
| DELETE | Delete data | Delete a user |

Example:

```js
// GET /api/v1/users
// Retrieve all users

// GET /api/v1/users/123
// Retrieve one user

// POST /api/v1/users
// Create a user

// PATCH /api/v1/users/123
// Update user details

// DELETE /api/v1/users/123
// Delete a user
```

## 1.2 Use Proper HTTP Status Codes

Status codes communicate the result of an HTTP request.

| Status | Meaning | Usage |
|---|---|---|
| 200 | OK | Successful request |
| 201 | Created | Resource created |
| 202 | Accepted | Processing accepted |
| 204 | No Content | Successful request without response body |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication required or failed |
| 403 | Forbidden | User lacks permission |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | Duplicate or conflicting resource |
| 422 | Unprocessable Content | Validation failure |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server failure |
| 503 | Service Unavailable | Service temporarily unavailable |

Example:

```js
app.post("/api/v1/users", async (req, res) => {
  const user = await User.create(req.body);

  res.status(201).json({
    success: true,
    message: "User created successfully",
    data: user,
  });
});
```

## 1.3 Use Consistent JSON Responses

Avoid returning completely different response structures from different endpoints.

Successful response:

```json
{
  "success": true,
  "message": "Users fetched successfully",
  "data": [
    {
      "id": "123",
      "name": "Monty"
    }
  ]
}
```

Error response:

```json
{
  "success": false,
  "message": "User not found",
  "error": {
    "code": "USER_NOT_FOUND"
  }
}
```

For validation errors, you can include field-specific details:

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    {
      "field": "email",
      "message": "Invalid email address"
    }
  ]
}
```

Do not expose database credentials, stack traces, internal paths, or sensitive information in production error responses.

## 1.4 Use Pagination

Returning thousands of database records in one response can affect performance.

Pagination divides results into smaller pages.

Example:

```text
GET /api/v1/users?page=1&limit=10
```

Express implementation:

```js
app.get("/api/v1/users", async (req, res, next) => {
  try {
    const page = Math.max(1, Number(req.query.page) || 1);
    const limit = Math.min(
      100,
      Math.max(1, Number(req.query.limit) || 10)
    );

    const skip = (page - 1) * limit;

    const users = await User.find()
      .skip(skip)
      .limit(limit);

    const total = await User.countDocuments();

    res.json({
      success: true,
      data: users,
      pagination: {
        page,
        limit,
        total,
        totalPages: Math.ceil(total / limit),
      },
    });
  } catch (error) {
    next(error);
  }
});
```

For very large or frequently changing datasets, cursor-based pagination is often more efficient than `skip()` and `limit()`.

## 1.5 Use Filtering, Sorting, and Searching

Examples:

```text
GET /api/v1/products?category=electronics

GET /api/v1/products?sort=price

GET /api/v1/products?search=laptop

GET /api/v1/products?minPrice=1000&maxPrice=5000
```

Implementation:

```js
app.get("/api/v1/products", async (req, res, next) => {
  try {
    const filter = {};

    if (req.query.category) {
      filter.category = req.query.category;
    }

    if (req.query.minPrice || req.query.maxPrice) {
      filter.price = {};

      if (req.query.minPrice) {
        filter.price.$gte = Number(req.query.minPrice);
      }

      if (req.query.maxPrice) {
        filter.price.$lte = Number(req.query.maxPrice);
      }
    }

    const sort = req.query.sort === "price" ? { price: 1 } : {};

    const products = await Product.find(filter).sort(sort);

    res.json({
      success: true,
      data: products,
    });
  } catch (error) {
    next(error);
  }
});
```

Always validate query parameters and allowlist permitted filters and sort fields. Never pass arbitrary client-supplied MongoDB query objects directly into database operations.

## 1.6 Other REST API Best Practices

- Use nouns for resource URLs, not action names.
- Keep endpoint naming consistent.
- Use HTTPS in production.
- Implement authentication and authorization.
- Validate all incoming data.
- Use pagination for large datasets.
- Add rate limiting.
- Avoid exposing internal database structure unnecessarily.
- Use environment variables for secrets.
- Document every public endpoint.
- Make important operations idempotent where possible.
- Avoid returning unnecessary sensitive fields.

Example of good resource naming:

```text
GET    /api/v1/users
GET    /api/v1/users/:id
POST   /api/v1/users
PATCH  /api/v1/users/:id
DELETE /api/v1/users/:id
```

Avoid:

```text
/getAllUsers
/createNewUser
/deleteUser
```

---

# 2. API Versioning

## What is API Versioning?

API versioning allows you to update an API without unexpectedly breaking existing applications.

Suppose you have an application with a mobile client using an existing API.

Later, you change the response format. The old application may stop working.

Versioning allows both versions to coexist.

### Example

```text
/api/v1/users
/api/v2/users
```

Version 1:

```json
{
  "name": "Monty"
}
```

Version 2:

```json
{
  "user": {
    "firstName": "Monty",
    "lastName": "Sasamal"
  }
}
```

## 2.1 URL-Based Versioning

This is a common and beginner-friendly approach.

```js
const express = require("express");

const app = express();

const v1Router = express.Router();
const v2Router = express.Router();

v1Router.get("/users", (req, res) => {
  res.json({
    version: "v1",
    users: [],
  });
});

v2Router.get("/users", (req, res) => {
  res.json({
    version: "v2",
    data: [],
  });
});

app.use("/api/v1", v1Router);
app.use("/api/v2", v2Router);
```

## 2.2 Other Versioning Strategies

| Strategy | Example |
|---|---|
| URL versioning | `/api/v1/users` |
| Query parameter | `/api/users?version=1` |
| Custom header | `API-Version: 1` |
| Media type | `Accept: application/vnd.example.v1+json` |

URL versioning is straightforward for most beginner and intermediate projects.

### Best Practices

- Avoid creating unnecessary versions.
- Maintain old versions during a planned migration period.
- Document breaking changes.
- Communicate deprecation dates.
- Keep version-specific behavior organized.

---

# 3. Centralized Error Handling

## What is Centralized Error Handling?

Centralized error handling means handling errors in one common middleware instead of writing response logic separately in every route.

Without centralized handling:

```js
app.get("/users", async (req, res) => {
  try {
    const users = await User.find();

    res.json(users);
  } catch (error) {
    res.status(500).json({
      message: error.message,
    });
  }
});
```

Repeating this code across many endpoints makes the backend difficult to maintain.

## 3.1 Create a Custom Error Class

Create `utils/AppError.js`:

```js
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);

    this.statusCode = statusCode;
    this.status = `${statusCode}`.startsWith("4")
      ? "fail"
      : "error";

    this.isOperational = true;

    Error.captureStackTrace(this, this.constructor);
  }
}

module.exports = AppError;
```

## 3.2 Create Centralized Error Middleware

Create `middleware/errorMiddleware.js`:

```js
function errorMiddleware(err, req, res, next) {
  const statusCode = err.statusCode || 500;

  res.status(statusCode).json({
    success: false,
    message:
      statusCode >= 500
        ? "Internal server error"
        : err.message,
  });
}

module.exports = errorMiddleware;
```

## 3.3 Use the Custom Error

```js
const AppError = require("./utils/AppError");

app.get("/users/:id", async (req, res, next) => {
  try {
    const user = await User.findById(req.params.id);

    if (!user) {
      throw new AppError("User not found", 404);
    }

    res.json({
      success: true,
      data: user,
    });
  } catch (error) {
    next(error);
  }
});
```

## 3.4 Register Error Middleware

```js
app.use(errorMiddleware);
```

Register it after your routes and not-found handler.

### Express 5 Important Note

Express 5 automatically forwards rejected promises and thrown errors from async route handlers to error middleware.

Therefore, this works in Express 5:

```js
app.get("/users", async (req, res) => {
  const users = await User.find();

  res.json(users);
});
```

You still need centralized error middleware to format the response.

For Express 4, use `try/catch` with `next(error)` or a wrapper such as `express-async-handler`.

### 404 Middleware

```js
app.use((req, res, next) => {
  next(new AppError("Route not found", 404));
});
```

### Middleware order

```text
Express Application
        |
        v
   JSON Middleware
        |
        v
   Authentication
        |
        v
      Routes
        |
        v
   404 Middleware
        |
        v
 Central Error Handler
```

---

# 4. Request Validation with Zod and Joi

## What is Request Validation?

Request validation checks whether incoming client data follows the expected rules before it reaches your business logic or database.

Example:

A registration API expects:

- Valid name.
- Valid email.
- Password with sufficient length.

Without validation, users can submit incomplete or invalid data.

## 4.1 Zod

Zod is a JavaScript/TypeScript schema validation library.

Install:

```bash
npm install zod
```

### Create a validation schema

```js
const { z } = require("zod");

const userSchema = z.object({
  name: z.string().min(2).max(50),

  email: z.string().email(),

  password: z.string().min(8),
});
```

### Validate request body

```js
app.post("/api/v1/register", (req, res, next) => {
  const result = userSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({
      success: false,
      errors: result.error.issues,
    });
  }

  res.json({
    success: true,
    message: "Validation successful",
    data: result.data,
  });
});
```

`safeParse()` returns a result rather than throwing a validation exception.

### Create reusable validation middleware

```js
function validate(schema) {
  return (req, res, next) => {
    const result = schema.safeParse(req.body);

    if (!result.success) {
      return res.status(400).json({
        success: false,
        errors: result.error.issues,
      });
    }

    req.validatedBody = result.data;

    next();
  };
}
```

Usage:

```js
app.post(
  "/api/v1/register",
  validate(userSchema),
  async (req, res) => {
    const user = await User.create(req.validatedBody);

    res.status(201).json({
      success: true,
      data: user,
    });
  }
);
```

For security, define schemas that explicitly allow accepted fields. Do not blindly pass unvalidated `req.body` into database update operations.

## 4.2 Joi

Joi is another popular JavaScript validation library.

Install:

```bash
npm install joi
```

Example:

```js
const Joi = require("joi");

const userSchema = Joi.object({
  name: Joi.string().min(2).max(50).required(),

  email: Joi.string().email().required(),

  password: Joi.string().min(8).required(),
});
```

Validation:

```js
const { error, value } = userSchema.validate(req.body);

if (error) {
  return res.status(400).json({
    success: false,
    message: error.details[0].message,
  });
}
```

### Zod vs Joi

| Feature | Zod | Joi |
|---|---|---|
| Main approach | Schema validation | Schema validation |
| TypeScript integration | Excellent | Supported |
| JavaScript projects | Yes | Yes |
| Parsing and transformation | Yes | Yes |
| Common use | Modern JS/TS applications | Backend validation |

**Recommendation:** Learn Zod first for modern JavaScript and TypeScript projects. Understand Joi as an alternative.

---

# 5. Logging with Winston and Pino

## What is Logging?

Logging means recording information about what happens inside your application.

Examples:

- Server started.
- User logged in.
- Payment failed.
- Database connection failed.
- API request received.
- Background job completed.

Logging helps developers debug errors and monitor production applications.

### Console logging

```js
console.log("Server started");
console.error("Database connection failed");
```

This is useful during development, but production applications need structured logging, log levels, timestamps, and suitable log destinations.

## 5.1 Log Levels

| Level | Purpose |
|---|---|
| error | Serious failures |
| warn | Potential problems |
| info | Important application events |
| http | HTTP request information |
| verbose | Detailed information |
| debug | Debugging details |

## 5.2 Winston

Install:

```bash
npm install winston
```

Create `config/logger.js`:

```js
const winston = require("winston");

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || "info",

  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),

  transports: [
    new winston.transports.Console(),

    new winston.transports.File({
      filename: "logs/error.log",
      level: "error",
    }),

    new winston.transports.File({
      filename: "logs/combined.log",
    }),
  ],
});

module.exports = logger;
```

Usage:

```js
const logger = require("./config/logger");

logger.info("Server started");

logger.warn("High request volume");

logger.error("Database connection failed");
```

Create the `logs` directory before using file transports, or configure your application to create it.

## 5.3 Pino

Pino is a high-performance structured logging library.

Install:

```bash
npm install pino pino-http
```

Create a logger:

```js
const pino = require("pino");

const logger = pino({
  level: process.env.LOG_LEVEL || "info",
});

module.exports = logger;
```

HTTP logging:

```js
const pinoHttp = require("pino-http");
const logger = require("./logger");

app.use(pinoHttp({
  logger,
}));
```

### Winston vs Pino

| Feature | Winston | Pino |
|---|---|---|
| Structured logging | Yes | Yes |
| Log levels | Yes | Yes |
| File transports | Built in | Usually configured separately |
| Performance focus | Flexible logging | High performance |
| Common use | General applications | High-throughput services |

### Logging Best Practices

- Use structured JSON logs.
- Include timestamps.
- Record request IDs for tracing.
- Never log passwords, access tokens, or payment secrets.
- Avoid logging sensitive personal information.
- Use appropriate log levels.
- Configure log retention and rotation.
- Send production logs to a monitoring platform when needed.

---

# 6. API Documentation with Swagger

## What is API Documentation?

API documentation explains how other developers can use your backend endpoints.

It describes:

- Endpoint URLs.
- HTTP methods.
- Request parameters.
- Request body.
- Authentication.
- Response structure.
- Error responses.

Swagger is commonly used with the OpenAPI Specification to describe REST APIs.

## 6.1 Install Swagger Packages

```bash
npm install swagger-ui-express swagger-jsdoc
```

## 6.2 Configure Swagger

Create `config/swagger.js`:

```js
const swaggerJsdoc = require("swagger-jsdoc");

const options = {
  definition: {
    openapi: "3.0.0",

    info: {
      title: "Node.js API",
      version: "1.0.0",
      description: "Professional REST API documentation",
    },

    servers: [
      {
        url: "http://localhost:3000",
      },
    ],
  },

  apis: ["./routes/*.js"],
};

const swaggerSpec = swaggerJsdoc(options);

module.exports = swaggerSpec;
```

## 6.3 Add Swagger to Express

```js
const swaggerUi = require("swagger-ui-express");

const swaggerSpec = require("./config/swagger");

app.use(
  "/api-docs",
  swaggerUi.serve,
  swaggerUi.setup(swaggerSpec)
);
```

Open:

```text
http://localhost:3000/api-docs
```

## 6.4 Document an API Endpoint

Create a route with OpenAPI comments:

```js
/**
 * @swagger
 * /api/v1/users:
 *   get:
 *     summary: Get all users
 *     tags: [Users]
 *     responses:
 *       200:
 *         description: Users fetched successfully
 */
router.get("/users", getUsers);
```

Swagger UI displays the documented endpoints in an interactive interface.

### Why Swagger?

- Frontend developers can understand the API.
- Backend developers can test endpoints.
- Teams can share a standard API contract.
- Documentation stays close to the code.

For production, keep documentation updated and restrict access if the API specification is private.

---

# 7. File Uploads with Multer

## What is File Upload?

File upload allows users to send files from the frontend to the backend.

Examples:

- Profile pictures.
- Resume uploads.
- Event documents.
- Product images.
- PDF notes.

Express does not parse multipart file uploads by itself. Multer is a middleware for handling `multipart/form-data`.

## 7.1 Install Multer

```bash
npm install multer
```

## 7.2 Configure Multer

Create `middleware/upload.js`:

```js
const multer = require("multer");

const storage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, "uploads/");
  },

  filename: (req, file, cb) => {
    const uniqueName = `${Date.now()}-${Math.round(
      Math.random() * 1e9
    )}`;

    cb(null, uniqueName);
  },
});

const upload = multer({
  storage,

  limits: {
    fileSize: 5 * 1024 * 1024,
  },

  fileFilter: (req, file, cb) => {
    const allowedTypes = [
      "image/jpeg",
      "image/png",
      "image/webp",
    ];

    if (allowedTypes.includes(file.mimetype)) {
      return cb(null, true);
    }

    cb(new Error("Only JPEG, PNG, and WebP files are allowed"));
  },
});

module.exports = upload;
```

Create the `uploads/` directory before uploading files.

## 7.3 Create Upload Route

```js
const upload = require("./middleware/upload");

app.post(
  "/api/v1/upload",
  upload.single("image"),
  (req, res) => {
    res.json({
      success: true,
      message: "File uploaded successfully",
      file: req.file,
    });
  }
);
```

The frontend must send the file using `FormData`.

```js
const formData = new FormData();

formData.append("image", file);

const response = await fetch("/api/v1/upload", {
  method: "POST",
  body: formData,
});

const result = await response.json();
```

Do not manually set the multipart `Content-Type` header in browser `fetch`; the browser needs to set its boundary.

## 7.4 Multer Methods

| Method | Purpose |
|---|---|
| `upload.single()` | Upload one file |
| `upload.array()` | Upload multiple files under one field |
| `upload.fields()` | Upload files from multiple fields |
| `upload.none()` | Accept text fields without files |
| `upload.any()` | Accept files from any field |

Example:

```js
upload.array("images", 5);
```

### File Upload Security

Checking `file.mimetype` alone is not sufficient because clients can send misleading MIME types.

For production:

- Validate actual file content/signatures.
- Allowlist extensions and MIME types.
- Set file size and count limits.
- Generate random filenames.
- Never trust client-supplied filenames.
- Store uploads outside executable application directories.
- Restrict upload routes to authorized users.
- Consider malware scanning for risky file types.
- Avoid serving uploaded HTML or executable files directly.

---

# 8. Cloudinary and Amazon S3

## Why Cloud Storage?

Storing uploaded files directly on a server creates problems:

- Server disk space is limited.
- Files may disappear during redeployment.
- Multiple backend instances need shared file storage.
- Backups and file delivery become difficult.

Cloud storage solves these problems by storing files separately from your application server.

## 8.1 Cloudinary

Cloudinary is a cloud media management platform.

It supports:

- Image uploads.
- Image transformations.
- Image resizing.
- Image optimization.
- CDN delivery.
- Video management.

Install:

```bash
npm install cloudinary multer
```

Configure:

```js
const cloudinary = require("cloudinary").v2;

cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET,
});
```

Upload a file:

```js
const result = await cloudinary.uploader.upload(
  req.file.path,
  {
    folder: "profile-images",
  }
);

console.log(result.secure_url);
```

For a production upload route, also clean up the temporary local file after a successful upload or failure.

## 8.2 Amazon S3

Amazon Simple Storage Service is an object storage service.

Common use cases:

- Images.
- Videos.
- PDFs.
- Backups.
- Documents.
- Application assets.

Install:

```bash
npm install @aws-sdk/client-s3
```

Configure:

```js
const {
  S3Client,
  PutObjectCommand,
} = require("@aws-sdk/client-s3");

const s3 = new S3Client({
  region: process.env.AWS_REGION,
});
```

Upload an object:

```js
const command = new PutObjectCommand({
  Bucket: process.env.AWS_BUCKET_NAME,
  Key: `uploads/${Date.now()}-${req.file.originalname}`,
  Body: req.file.buffer,
  ContentType: req.file.mimetype,
});

await s3.send(command);
```

This example assumes Multer is configured with memory storage. In production, prefer random object keys, validate file contents, and use IAM roles or temporary credentials rather than hardcoded AWS access keys.

### Cloudinary vs S3

| Feature | Cloudinary | Amazon S3 |
|---|---|---|
| Main purpose | Media management | Object storage |
| Image transformations | Built in | Usually external processing |
| CDN integration | Available | Can integrate with CloudFront |
| Video support | Yes | Stores video objects |
| Best use | Image-heavy applications | General file storage |

**Which should you learn first?**

Learn Cloudinary first for profile images and product images. Learn S3 when you need general-purpose cloud file storage.

---

# 9. Email Integration with Nodemailer

## What is Email Integration?

Email integration allows your backend to send emails automatically.

Examples:

- Registration confirmation.
- Email verification.
- Password reset.
- Order confirmation.
- Payment receipt.
- Event ticket confirmation.

Nodemailer is a Node.js library for sending emails using SMTP or supported transport services.

## 9.1 Install Nodemailer

```bash
npm install nodemailer
```

## 9.2 Configure Email Transport

```js
const nodemailer = require("nodemailer");

const transporter = nodemailer.createTransport({
  host: process.env.SMTP_HOST,
  port: Number(process.env.SMTP_PORT),
  secure: process.env.SMTP_SECURE === "true",

  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASSWORD,
  },
});
```

Use the SMTP settings provided by your email provider. For example, port 465 commonly uses TLS immediately, while port 587 commonly uses STARTTLS.

## 9.3 Send an Email

```js
async function sendEmail(to, subject, message) {
  const info = await transporter.sendMail({
    from: process.env.EMAIL_FROM,
    to,
    subject,
    text: message,
  });

  return info;
}
```

Usage:

```js
await sendEmail(
  "user@example.com",
  "Welcome",
  "Your account has been created successfully."
);
```

## 9.4 Send HTML Email

```js
await transporter.sendMail({
  from: process.env.EMAIL_FROM,
  to: "user@example.com",
  subject: "Order Confirmation",

  html: `
    <h2>Order Confirmed</h2>
    <p>Your order has been received.</p>
  `,
});
```

For user-provided content, escape HTML or use a safe templating system.

### Important Best Practices

- Never expose SMTP credentials.
- Use a verified sending domain.
- Configure SPF, DKIM, and DMARC.
- Handle failed email delivery.
- Avoid sending emails directly in time-sensitive request handlers when delivery can be queued.
- Use retry logic for temporary failures.
- Do not send passwords or sensitive authentication tokens in plain-text emails.

---

# 10. Payment Gateway Integration

## What is a Payment Gateway?

A payment gateway allows applications to accept payments electronically.

Examples:

- Razorpay.
- Stripe.
- PayPal.

Typical applications:

- E-commerce.
- Event ticket booking.
- Subscription platforms.
- Online services.
- Course purchases.

### Payment architecture

```text
Frontend
   |
   | Create payment request
   v
Node.js Backend
   |
   | Create payment order
   v
Payment Gateway
   |
   | Return order details
   v
Frontend Checkout
   |
   | User completes payment
   v
Payment Gateway
   |
   | Sends signed webhook
   v
Node.js Backend
   |
   | Verify and update order
   v
MongoDB
```

## 10.1 Example: Razorpay Integration

Install:

```bash
npm install razorpay
```

Configure:

```js
const Razorpay = require("razorpay");

const razorpay = new Razorpay({
  key_id: process.env.RAZORPAY_KEY_ID,
  key_secret: process.env.RAZORPAY_KEY_SECRET,
});
```

## 10.2 Create Payment Order

```js
app.post("/api/v1/payments/create-order", async (req, res, next) => {
  try {
    const amount = 50000; // ₹500 in paise

    const order = await razorpay.orders.create({
      amount,
      currency: "INR",
      receipt: `receipt_${Date.now()}`,
    });

    res.status(201).json({
      success: true,
      order,
      key: process.env.RAZORPAY_KEY_ID,
    });
  } catch (error) {
    next(error);
  }
});
```

**Important:** The example uses a fixed amount for learning. In a real application, retrieve the product or ticket price from your database and calculate the amount on the server. Never trust an amount sent directly by the frontend.

## 10.3 Verify Payment Signature

After checkout, the frontend receives payment details.

The backend must verify the payment signature using the gateway's documented procedure.

```js
const crypto = require("crypto");

function verifyPaymentSignature(req, res, next) {
  const {
    razorpay_order_id,
    razorpay_payment_id,
    razorpay_signature,
  } = req.body;

  const expectedSignature = crypto
    .createHmac("sha256", process.env.RAZORPAY_KEY_SECRET)
    .update(`${razorpay_order_id}|${razorpay_payment_id}`)
    .digest("hex");

  const expected = Buffer.from(expectedSignature);
  const received = Buffer.from(razorpay_signature || "");

  if (
    expected.length !== received.length ||
    !crypto.timingSafeEqual(expected, received)
  ) {
    return res.status(400).json({
      success: false,
      message: "Invalid payment signature",
    });
  }

  next();
}
```

Use the verified order and payment IDs to check the corresponding database order. Do not mark an order paid based only on a frontend success screen.

## 10.4 Payment Best Practices

- Create payment orders on the backend.
- Calculate prices on the backend.
- Verify signatures.
- Verify payment status with the gateway when necessary.
- Use webhooks for reliable asynchronous confirmation.
- Store gateway order and payment IDs.
- Make payment processing idempotent.
- Never store card numbers or CVVs yourself.
- Never expose payment secrets to the frontend.

---

# 11. Background Jobs

## What Are Background Jobs?

A background job is a task that runs outside the immediate HTTP request-response cycle.

Some tasks take time and should not block the API response.

Examples:

- Sending emails.
- Generating PDFs.
- Processing images.
- Creating reports.
- Sending bulk notifications.
- Processing uploaded videos.

### Without background jobs

```text
Client Request
      |
      v
Node.js API
      |
      v
Generate Report
      |
      v
Send Email
      |
      v
Return Response
```

The client waits for all operations to finish.

### With background jobs

```text
Client Request
      |
      v
Node.js API
      |
      v
Add Job to Queue
      |
      v
Return Response
      |
      v
Background Worker
      |
      v
Generate Report
      |
      v
Send Email
```

The API responds quickly while the worker performs the longer task.

Example:

```js
app.post("/api/v1/reports", async (req, res) => {
  // Enqueue report generation here.

  res.status(202).json({
    success: true,
    message: "Report generation started",
  });
});
```

`202 Accepted` is suitable when processing has been accepted but is not yet complete.

---

# 12. Queues with BullMQ and Redis

## What is a Queue?

A queue stores jobs until workers process them.

Example:

Suppose 1,000 users register at the same time and each needs a welcome email.

Instead of sending all emails inside API requests, the backend adds jobs to a queue.

Workers process the jobs in the background.

### Queue architecture

```text
             Express API
                  |
                  v
             BullMQ Queue
                  |
                  v
                 Redis
                  |
          +-------+-------+
          |               |
          v               v
       Worker 1         Worker 2
          |               |
          v               v
       Send Email      Send Email
```

BullMQ is a Node.js job queue built on Redis.

## 12.1 Install BullMQ

```bash
npm install bullmq ioredis
```

Make sure a Redis server is running.

## 12.2 Create a Queue

Create `queues/emailQueue.js`:

```js
const { Queue } = require("bullmq");

const connection = {
  host: process.env.REDIS_HOST || "127.0.0.1",
  port: Number(process.env.REDIS_PORT || 6379),
};

const emailQueue = new Queue("email-queue", {
  connection,
});

module.exports = emailQueue;
```

## 12.3 Add a Job

```js
const emailQueue = require("./queues/emailQueue");

app.post("/api/v1/send-email", async (req, res, next) => {
  try {
    await emailQueue.add("welcome-email", {
      email: req.body.email,
      name: req.body.name,
    });

    res.status(202).json({
      success: true,
      message: "Email job added to queue",
    });
  } catch (error) {
    next(error);
  }
});
```

Validate the email and other input before adding the job.

## 12.4 Create a Worker

Create `workers/emailWorker.js`:

```js
const { Worker } = require("bullmq");

const connection = {
  host: process.env.REDIS_HOST || "127.0.0.1",
  port: Number(process.env.REDIS_PORT || 6379),
};

const worker = new Worker(
  "email-queue",

  async (job) => {
    console.log("Processing job:", job.id);

    const { email, name } = job.data;

    // Call your email service here.
    console.log(`Sending welcome email to ${name}: ${email}`);

    return {
      success: true,
    };
  },

  {
    connection,
    concurrency: 5,
  }
);

worker.on("completed", (job) => {
  console.log("Job completed:", job.id);
});

worker.on("failed", (job, error) => {
  console.error("Job failed:", job?.id, error.message);
});
```

Run the API and worker as separate processes.

### 12.5 Job Retry

BullMQ supports retry attempts and backoff strategies.

```js
await emailQueue.add(
  "welcome-email",
  {
    email: "user@example.com",
  },
  {
    attempts: 3,

    backoff: {
      type: "exponential",
      delay: 1000,
    },

    removeOnComplete: 100,
    removeOnFail: 500,
  }
);
```

### Important Concepts

| Concept | Meaning |
|---|---|
| Queue | Stores jobs |
| Producer | Adds jobs |
| Worker | Processes jobs |
| Redis | Stores queue data |
| Retry | Attempts failed jobs again |
| Backoff | Waits before retrying |
| Concurrency | Number of jobs processed simultaneously |
| Job ID | Identifies a job |

### Background Job Best Practices

- Make jobs idempotent where possible.
- Handle failed jobs.
- Configure retry limits.
- Monitor queue length.
- Avoid storing unnecessarily large job payloads.
- Store job status if users need to track progress.
- Keep workers separate from API processes when appropriate.

---

# 13. Caching with Redis

## What is Caching?

Caching stores frequently accessed data temporarily so the application does not need to retrieve or calculate it repeatedly.

Example:

Suppose 10,000 users request the same product list.

Without caching, the backend may query MongoDB every time.

With caching, the backend can reuse previously retrieved results until the cache expires or is invalidated.

### Without caching

```text
Client
  |
  v
Node.js API
  |
  v
MongoDB
  |
  v
Response
```

### With caching

```text
Client
  |
  v
Node.js API
  |
  v
Redis Cache
  |
  +---- Cache Hit ----> Return Data
  |
  +---- Cache Miss ---> MongoDB
                           |
                           v
                       Save in Redis
                           |
                           v
                       Return Data
```

## 13.1 Install Redis Client

```bash
npm install redis
```

## 13.2 Connect to Redis

Create `config/redis.js`:

```js
const { createClient } = require("redis");

const redis = createClient({
  url: process.env.REDIS_URL || "redis://127.0.0.1:6379",
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

async function connectRedis() {
  if (!redis.isOpen) {
    await redis.connect();
  }
}

module.exports = {
  redis,
  connectRedis,
};
```

Call `connectRedis()` during application startup and handle connection failures appropriately.

## 13.3 Save Data in Redis

```js
await redis.set(
  "user:123",
  JSON.stringify({
    name: "Monty",
    email: "monty@example.com",
  }),
  {
    EX: 60,
  }
);
```

`EX: 60` means the cache expires after 60 seconds.

## 13.4 Read Cached Data

```js
const cachedUser = await redis.get("user:123");

if (cachedUser) {
  console.log(JSON.parse(cachedUser));
}
```

## 13.5 Practical Cache Example

```js
app.get("/api/v1/products", async (req, res, next) => {
  try {
    const cacheKey = "products:all";

    const cachedProducts = await redis.get(cacheKey);

    if (cachedProducts) {
      return res.json({
        success: true,
        source: "cache",
        data: JSON.parse(cachedProducts),
      });
    }

    const products = await Product.find();

    await redis.set(
      cacheKey,
      JSON.stringify(products),
      {
        EX: 60,
      }
    );

    res.json({
      success: true,
      source: "database",
      data: products,
    });
  } catch (error) {
    next(error);
  }
});
```

## 13.6 Cache Invalidation

Suppose the product price changes.

The old cached product data is now incorrect.

Delete the relevant cache key after a successful update:

```js
await Product.findByIdAndUpdate(productId, updateData);

await redis.del("products:all");
```

For larger applications, use consistent cache keys and invalidation strategies.

### Redis Use Cases

- API response caching.
- Session storage.
- Rate limiting.
- Background job queues.
- Real-time event distribution.
- Temporary verification codes.
- Online presence.

**Important:** Redis is not automatically a replacement for MongoDB. It is often used alongside a persistent database.

---

# 14. Cron Jobs

## What is a Cron Job?

A cron job is a task scheduled to execute automatically at a particular time or interval.

Examples:

- Send daily reminders.
- Delete expired temporary records.
- Generate weekly reports.
- Reset daily counters.
- Send subscription renewal alerts.

## 14.1 Install node-cron

```bash
npm install node-cron
```

## 14.2 Create a Cron Job

```js
const cron = require("node-cron");

cron.schedule("* * * * *", () => {
  console.log("Task running every minute");
});
```

## 14.3 Cron Expression

A standard five-field cron expression:

```text
* * * * *
| | | | |
| | | | +---- Day of week
| | | +------ Month
| | +-------- Day of month
| +---------- Hour
+------------ Minute
```

Examples:

| Expression | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `0 * * * *` | Every hour |
| `0 0 * * *` | Every day at midnight |
| `0 9 * * *` | Every day at 9 AM |
| `0 0 * * 0` | Every Sunday at midnight |
| `*/5 * * * *` | Every five minutes |

## 14.4 Practical Example

Delete expired verification records every day:

```js
const cron = require("node-cron");

cron.schedule("0 0 * * *", async () => {
  try {
    await VerificationToken.deleteMany({
      expiresAt: {
        $lt: new Date(),
      },
    });

    console.log("Expired tokens deleted");
  } catch (error) {
    console.error("Cron job failed:", error);
  }
});
```

### Cron Job vs Background Queue

| Cron Job | Background Queue |
|---|---|
| Runs on a schedule | Processes submitted jobs |
| Time-based | Event/job-based |
| Example: Daily report | Example: Send welcome email |
| Can enqueue jobs | Can retry failed jobs |

For multiple server instances, ensure only one scheduler runs a given scheduled task or use a distributed locking/scheduling strategy. Also account for the application's timezone.

---

# 15. Webhooks

## What is a Webhook?

A webhook is an HTTP callback sent by one application to another when a specific event occurs.

It allows external services to notify your backend automatically.

Examples:

- Razorpay notifies your backend when a payment succeeds.
- GitHub notifies your backend when code is pushed.
- Stripe notifies your backend when a subscription changes.
- A delivery service notifies your backend when an order is delivered.

### API polling vs Webhooks

**Polling:**

Your backend repeatedly asks an external service whether something happened.

```text
Backend ---- Are there updates? ----> Service
Backend ---- Are there updates? ----> Service
Backend ---- Are there updates? ----> Service
```

**Webhook:**

The external service sends a request when an event occurs.

```text
External Service
       |
       | Event occurs
       v
POST /api/webhooks/payment
       |
       v
Node.js Backend
       |
       v
Process Event
```

Webhooks reduce unnecessary repeated requests.

## 15.1 Create a Webhook Endpoint

Example:

```js
app.post("/api/webhooks/example", (req, res) => {
  const event = req.body;

  console.log("Webhook received:", event);

  res.status(200).json({
    received: true,
  });
});
```

This is only a basic example. Never trust webhook data until its signature has been verified.

## 15.2 Verify Webhook Signature

Many payment providers sign webhook payloads using a secret.

Example HMAC verification pattern:

```js
const crypto = require("crypto");

function verifyWebhookSignature(rawBody, signature, secret) {
  const expected = crypto
    .createHmac("sha256", secret)
    .update(rawBody)
    .digest("hex");

  const received = Buffer.from(signature || "");
  const expectedBuffer = Buffer.from(expected);

  return (
    received.length === expectedBuffer.length &&
    crypto.timingSafeEqual(received, expectedBuffer)
  );
}
```

Use the exact signature format and headers specified by the provider. Some providers use a different algorithm or encoding.

## 15.3 Raw Body Handling

For a provider that signs the raw request body, configure the webhook route before general JSON parsing.

```js
const express = require("express");

const app = express();

app.post(
  "/api/webhooks/payment",
  express.raw({
    type: "application/json",
  }),
  async (req, res, next) => {
    try {
      const signature = req.headers["x-webhook-signature"];

      const valid = verifyWebhookSignature(
        req.body,
        signature,
        process.env.WEBHOOK_SECRET
      );

      if (!valid) {
        return res.status(400).send("Invalid signature");
      }

      const event = JSON.parse(req.body.toString());

      // Process the verified event.

      res.status(200).json({
        received: true,
      });
    } catch (error) {
      next(error);
    }
  }
);

app.use(express.json());
```

The header name and verification algorithm must match your payment provider's documentation.

## 15.4 Webhook Best Practices

- Verify signatures before processing events.
- Use HTTPS.
- Process events idempotently.
- Store event IDs to prevent duplicate processing.
- Return success responses quickly after safely accepting the event.
- Queue slow processing tasks.
- Retry transient failures.
- Monitor failed webhook deliveries.
- Never trust the frontend's payment success response as the final authority.

### Why Idempotency Matters

Payment providers may send the same webhook more than once.

Without idempotency, your application might:

- Credit a wallet twice.
- Confirm an order twice.
- Send duplicate receipts.
- Fulfil the same order multiple times.

Store a unique provider event ID or payment transaction ID and ensure that an event cannot be applied more than once.

---

# 16. Putting Everything Together: Professional API Architecture

A production backend combines all these concepts.

### Architecture

```text
                   Frontend
                React / Next.js
                       |
                       v
                  API Request
                       |
                       v
               Node.js + Express
                       |
          +------------+------------+
          |            |            |
          v            v            v
     Validation    Authentication  Rate Limit
          |            |            |
          +------------+------------+
                       |
                       v
                   Controllers
                       |
                       v
                   Services
                       |
       +---------------+---------------+
       |               |               |
       v               v               v
    MongoDB          Redis        Third-party APIs
       |               |          |      |       |
       |               |          v      v       v
       |               |        Email Payment Cloud
       |               |
       |               v
       |          Cache / Queue
       |               |
       |               v
       |          Background Workers
       |
       v
   Persistent Data

Additional Infrastructure:
- Centralized Error Handling
- Logging
- Swagger Documentation
- Cron Scheduler
- Webhook Endpoints
```

## Recommended Backend Folder Structure

```text
backend/
│
├── config/
│   ├── db.js
│   ├── redis.js
│   ├── cloudinary.js
│   ├── payment.js
│   └── swagger.js
│
├── controllers/
│   ├── authController.js
│   ├── userController.js
│   ├── uploadController.js
│   └── paymentController.js
│
├── services/
│   ├── emailService.js
│   ├── paymentService.js
│   └── storageService.js
│
├── middleware/
│   ├── authMiddleware.js
│   ├── validateMiddleware.js
│   ├── uploadMiddleware.js
│   └── errorMiddleware.js
│
├── models/
│   ├── User.js
│   ├── Product.js
│   ├── Order.js
│   └── Notification.js
│
├── routes/
│   ├── authRoutes.js
│   ├── userRoutes.js
│   ├── uploadRoutes.js
│   ├── paymentRoutes.js
│   └── webhookRoutes.js
│
├── queues/
│   └── emailQueue.js
│
├── workers/
│   └── emailWorker.js
│
├── jobs/
│   └── scheduledJobs.js
│
├── utils/
│   ├── AppError.js
│   └── logger.js
│
├── app.js
├── server.js
└── package.json
```

---

# 17. Practical Projects

## Beginner Projects

### Project 1: Professional CRUD API

Features:
- REST API conventions.
- API versioning.
- Pagination.
- Filtering and sorting.
- Centralized error handling.
- Zod validation.

### Project 2: File Upload API

Features:
- Multer.
- Image validation.
- Cloudinary integration.
- File deletion.
- File URL storage in MongoDB.

### Project 3: Email Service

Features:
- Nodemailer.
- Welcome emails.
- Email verification.
- Password reset.
- HTML email templates.

## Intermediate Projects

### Project 4: E-commerce Backend

Features:
- User authentication.
- Product management.
- Shopping cart.
- Order management.
- Razorpay or Stripe integration.
- Payment signature verification.
- Webhooks.
- Order confirmation emails.

### Project 5: Background Job System

Features:
- BullMQ.
- Redis.
- Email queue.
- Job retries.
- Failed-job monitoring.
- Worker processes.

### Project 6: Redis Caching API

Features:
- Cache frequently requested data.
- TTL configuration.
- Cache invalidation.
- Database fallback.
- Cache performance comparison.

## Advanced Project

### Project 7: Production-ready Event Booking Backend

Build an event booking backend with:

- Registration and login.
- Role-based access control.
- Event management.
- Ticket booking.
- Payment gateway integration.
- Payment verification.
- Webhook handling.
- QR ticket generation.
- Email confirmation.
- Background email queue.
- Redis caching.
- Scheduled event reminders.
- Centralized logging.
- Swagger documentation.
- File uploads for event posters.

Recommended stack:

```text
Runtime: Node.js
Framework: Express
Database: MongoDB
ODM: Mongoose
Validation: Zod
Logging: Pino
Documentation: Swagger
File Upload: Multer
Cloud Storage: Cloudinary
Email: Nodemailer
Payments: Razorpay
Queue: BullMQ
Cache: Redis
Scheduling: node-cron
```

---

# 18. Interview Questions and Answers

**Q1. What makes an API production-ready?**

Consistent API design, validation, authentication, authorization, error handling, logging, documentation, security, monitoring, and scalability.

**Q2. What is REST?**

REST is an architectural style for designing networked APIs around resources and standard HTTP methods.

**Q3. What is API versioning?**

API versioning allows different API versions to coexist so existing clients are not unexpectedly broken by changes.

**Q4. What is centralized error handling?**

A common error middleware that processes errors and sends consistent responses.

**Q5. What is Zod?**

Zod is a JavaScript and TypeScript schema validation library.

**Q6. What is Joi?**

Joi is a schema-based JavaScript data validation library.

**Q7. What is the difference between Winston and Pino?**

Both are structured logging libraries. Winston provides flexible transports, while Pino focuses on high-performance structured logging.

**Q8. What is Swagger?**

Swagger is a collection of tools commonly used to describe, document, and test APIs using the OpenAPI Specification.

**Q9. What is Multer?**

Multer is Express middleware used to handle `multipart/form-data`, especially file uploads.

**Q10. Why use Cloudinary?**

Cloudinary provides cloud-based media storage, delivery, optimization, and image transformation.

**Q11. What is Amazon S3?**

Amazon S3 is an object storage service used to store files and other data.

**Q12. What is Nodemailer?**

Nodemailer is a Node.js library for sending emails using SMTP and supported transport services.

**Q13. What is a payment gateway?**

A payment gateway is a service that facilitates electronic payments between customers and merchants.

**Q14. What is a background job?**

A task processed separately from the immediate HTTP request-response cycle.

**Q15. What is a queue?**

A queue stores jobs until background workers process them.

**Q16. What is BullMQ?**

BullMQ is a Redis-based job queue library for Node.js.

**Q17. What is Redis?**

Redis is an in-memory data store commonly used for caching, queues, sessions, and real-time data.

**Q18. What is caching?**

Caching stores frequently accessed data temporarily to reduce repeated database queries and improve response times.

**Q19. What is cache invalidation?**

Cache invalidation is the process of removing or updating cached data when the original data changes.

**Q20. What is a cron job?**

A scheduled task that executes automatically at specified times or intervals.

**Q21. What is a webhook?**

A webhook is an HTTP callback sent by one application to another when an event occurs.

**Q22. What is the difference between polling and webhooks?**

Polling repeatedly requests updates, while webhooks send an event notification when something happens.

**Q23. Why is webhook signature verification important?**

It helps confirm that the request came from the expected provider and that the signed payload was not modified.

**Q24. What is idempotency?**

An operation is idempotent when repeating the same operation does not produce additional unintended effects.

**Q25. Why should email sending use a queue?**

Email providers may respond slowly or temporarily fail. A queue allows retries and prevents email processing from unnecessarily delaying API responses.

---

# 19. Practice Assignments

## Beginner

- [ ] Build a REST API with proper HTTP methods.
- [ ] Implement API versioning.
- [ ] Add pagination and filtering.
- [ ] Create a custom error class.
- [ ] Implement centralized error middleware.
- [ ] Validate registration data with Zod.
- [ ] Configure Pino or Winston.
- [ ] Generate Swagger documentation.

## Intermediate

- [ ] Upload images using Multer.
- [ ] Store images using Cloudinary.
- [ ] Send emails using Nodemailer.
- [ ] Integrate a payment gateway in test mode.
- [ ] Verify payment signatures.
- [ ] Create a BullMQ queue.
- [ ] Process jobs using a separate worker.
- [ ] Cache API responses using Redis.

## Advanced

- [ ] Implement automatic email retries.
- [ ] Create scheduled cron jobs.
- [ ] Implement signed webhook endpoints.
- [ ] Prevent duplicate webhook processing.
- [ ] Build a complete event booking backend.
- [ ] Add production logging and monitoring.
- [ ] Document all API endpoints.
- [ ] Deploy the backend and its supporting services.

---

# 20. Quick Revision Cheat Sheet

| Technology / Concept | Purpose |
|---|---|
| REST | API architecture |
| API Versioning | Maintain multiple API versions |
| Error Middleware | Centralized error handling |
| Zod | Request validation |
| Joi | Request validation |
| Winston | Logging |
| Pino | High-performance logging |
| Swagger | API documentation |
| Multer | File uploads |
| Cloudinary | Cloud media storage |
| Amazon S3 | Cloud object storage |
| Nodemailer | Email sending |
| Razorpay | Payment processing |
| Stripe | Payment processing |
| Background Jobs | Process tasks outside requests |
| BullMQ | Job queue |
| Redis | Cache and queue data store |
| Cron | Scheduled task execution |
| Webhooks | Event-based HTTP callbacks |

### Important Commands

```bash
# Validation
npm install zod joi

# Logging
npm install winston
npm install pino pino-http

# API Documentation
npm install swagger-ui-express swagger-jsdoc

# File Upload
npm install multer

# Cloudinary
npm install cloudinary

# AWS S3
npm install @aws-sdk/client-s3

# Email
npm install nodemailer

# Payment
npm install razorpay

# Queue
npm install bullmq ioredis

# Redis
npm install redis

# Cron
npm install node-cron
```

---

# 21. Module Completion Checklist

You should be able to:

- [ ] Design professional REST APIs.
- [ ] Follow correct HTTP methods and status codes.
- [ ] Implement pagination, filtering, and sorting.
- [ ] Implement API versioning.
- [ ] Build centralized error handling.
- [ ] Validate requests using Zod or Joi.
- [ ] Implement structured logging using Winston or Pino.
- [ ] Generate API documentation using Swagger.
- [ ] Upload files using Multer.
- [ ] Integrate Cloudinary or Amazon S3.
- [ ] Send emails using Nodemailer.
- [ ] Integrate a payment gateway.
- [ ] Verify payment signatures.
- [ ] Create background jobs.
- [ ] Process queues using BullMQ and Redis.
- [ ] Implement Redis caching.
- [ ] Schedule tasks using cron jobs.
- [ ] Build and verify webhooks.
- [ ] Understand idempotency and retry handling.
- [ ] Design a production-ready backend architecture.

## Final Goal

**Module 13 is complete when you can independently build and deploy a professional backend API that supports validation, logging, documentation, cloud uploads, email, payments, background processing, caching, scheduling, and secure webhook integrations.**

### Recommended Learning Priority

1. REST API best practices and API versioning.
2. Centralized error handling.
3. Zod validation.
4. Pino logging.
5. Swagger documentation.
6. Multer and Cloudinary.
7. Nodemailer.
8. Payment gateway and webhooks.
9. Redis and BullMQ.
10. Cron jobs and production architecture.

**Practical advice:** Do not try to master every third-party service at once. First understand the backend concepts, then integrate one provider at a time. Build the event booking backend as your final practical project.