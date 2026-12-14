# Module 10: Backend Security — Complete Node.js Backend Notes

Backend security protects your application, users, APIs, and database from unauthorized access, malicious requests, data theft, and attacks.

A backend developer must understand not only how to build APIs but also how to protect them.

## 1. CORS Security

### What Is CORS?

CORS stands for **Cross-Origin Resource Sharing**.

It is a browser security mechanism that controls whether a web page from one origin can access resources from another origin.

An origin consists of:

- Protocol: `http` or `https`
- Domain: `example.com`
- Port: `3000`, `5000`, etc.

For example:

```text
Frontend: http://localhost:3000
Backend:  http://localhost:5000
```

These are different origins because their ports are different.

### Why Do We Need CORS?

Browsers implement the Same-Origin Policy to restrict cross-origin requests.

CORS allows a server to explicitly permit selected origins.

### Install CORS

```bash
npm install cors
```

### Basic CORS Configuration

```javascript
import express from "express";
import cors from "cors";

const app = express();

app.use(cors());

app.listen(5000);
```

This allows browser requests from any origin. It is convenient for development but usually too permissive for production.

### Allow a Specific Origin

```javascript
app.use(
  cors({
    origin: "http://localhost:3000"
  })
);
```

### Allow Multiple Origins

```javascript
const allowedOrigins = [
  "http://localhost:3000",
  "https://mywebsite.com"
];

app.use(
  cors({
    origin: allowedOrigins
  })
);
```

### Configure CORS with Credentials

When using cookies for authentication:

```javascript
app.use(
  cors({
    origin: "https://mywebsite.com",
    credentials: true,
    methods: ["GET", "POST", "PUT", "PATCH", "DELETE"],
    allowedHeaders: ["Content-Type", "Authorization"]
  })
);
```

Frontend example:

```javascript
fetch("https://api.mywebsite.com/profile", {
  method: "GET",
  credentials: "include"
});
```

### Important CORS Security Rules

- Do not blindly allow every origin in production.
- Do not combine wildcard origin (`*`) with credentialed requests.
- Allow only trusted frontend origins.
- Validate origins carefully.
- Remember that CORS is not authentication or authorization.

**Important:** CORS mainly controls browser access. It does not prevent Postman, curl, scripts, or other servers from calling your API.

---

## 2. Helmet.js

### What Is Helmet.js?

Helmet is Express middleware that helps secure HTTP applications by setting appropriate HTTP response headers.

These headers reduce exposure to certain browser-based attacks.

### Install Helmet

```bash
npm install helmet
```

### Basic Implementation

```javascript
import express from "express";
import helmet from "helmet";

const app = express();

app.use(helmet());

app.get("/", (req, res) => {
  res.send("Secure Express Server");
});

app.listen(5000);
```

Helmet enables several security-related headers.

### Important Security Headers

| Header | Purpose |
|---|---|
| `Content-Security-Policy` | Controls permitted content sources |
| `X-Content-Type-Options` | Helps prevent MIME-type sniffing |
| `Strict-Transport-Security` | Enforces HTTPS in supported browsers |
| `X-Frame-Options` | Helps prevent clickjacking |
| `Referrer-Policy` | Controls referrer information |
| `Cross-Origin-Opener-Policy` | Helps isolate browsing contexts |

### Custom Content Security Policy

```javascript
app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        scriptSrc: ["'self'"],
        styleSrc: ["'self'"],
        imgSrc: ["'self'", "data:", "https:"]
      }
    }
  })
);
```

A strict Content Security Policy may break external scripts, styles, or images if they are not explicitly permitted. Test it with your actual frontend before deploying.

### Why Is Helmet Important?

It provides security headers that help reduce risks such as:

- Clickjacking
- Certain XSS scenarios
- MIME sniffing attacks
- Insecure transport in supported browsers

**Remember:** Helmet is an additional security layer. It does not replace input validation, authentication, or authorization.

---

## 3. Rate Limiting

### What Is Rate Limiting?

Rate limiting restricts how many requests a client can make within a specific period.

For example:

```text
Maximum: 100 requests
Time: 15 minutes
```

If a client exceeds the limit, the server can reject additional requests temporarily.

### Why Is Rate Limiting Needed?

It helps reduce:

- Brute-force login attempts
- Password guessing
- API abuse
- Excessive automated requests
- Some forms of denial-of-service activity

Rate limiting does not stop every denial-of-service attack, especially large distributed attacks.

### Install Express Rate Limit

```bash
npm install express-rate-limit
```

### Basic Implementation

```javascript
import express from "express";
import { rateLimit } from "express-rate-limit";

const app = express();

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8",
  legacyHeaders: false,
  message: {
    success: false,
    message: "Too many requests. Try again later."
  }
});

app.use(limiter);

app.listen(5000);
```

### Apply Rate Limiting Only to Login

A stricter limit is useful for sensitive endpoints.

```javascript
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 5,
  message: {
    message: "Too many login attempts. Try again later."
  }
});

app.use("/api/auth/login", loginLimiter);
```

### Different Rate Limits

| Endpoint | Example Limit |
|---|---|
| Public API | 100 requests / 15 min |
| Login | 5 requests / 15 min |
| Password reset | 3 requests / hour |
| OTP verification | Strict, application-specific limit |

These are illustrative values, not universal production settings.

### Important Production Consideration

The default in-memory rate-limit store is not shared across multiple server instances.

For distributed deployments, use a shared store such as Redis.

Also configure trusted proxy settings correctly when deploying behind a reverse proxy. Incorrect proxy configuration can make IP-based limits unreliable.

---

## 4. Input Validation

### What Is Input Validation?

Input validation checks whether data received from users follows the expected format and rules.

Never trust frontend input.

A user can bypass frontend validation and send requests directly using Postman, curl, or a custom script.

### Example of Invalid Input

Expected:

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "age": 22
}
```

Malicious or invalid input:

```json
{
  "name": "",
  "email": "not-an-email",
  "age": -500
}
```

The backend must validate the request before processing it.

### Install Zod

Zod is a JavaScript/TypeScript schema validation library.

```bash
npm install zod
```

### Create a Validation Schema

```javascript
import { z } from "zod";

const userSchema = z.object({
  name: z.string().trim().min(2).max(50),

  email: z.string().email(),

  age: z.number().int().min(18).max(100)
});
```

### Validate Incoming Data

```javascript
const result = userSchema.safeParse(req.body);

if (!result.success) {
  return res.status(400).json({
    success: false,
    errors: result.error.issues
  });
}

const userData = result.data;
```

### Create Reusable Validation Middleware

```javascript
const validate = (schema) => {
  return (req, res, next) => {
    const result = schema.safeParse(req.body);

    if (!result.success) {
      return res.status(400).json({
        success: false,
        errors: result.error.issues
      });
    }

    req.validatedBody = result.data;

    next();
  };
};
```

### Use Validation Middleware

```javascript
app.post("/api/users", validate(userSchema), async (req, res) => {
  const userData = req.validatedBody;

  res.status(201).json({
    success: true,
    userData
  });
});
```

### Validate Different Request Locations

Validate each input source independently:

- `req.body`
- `req.params`
- `req.query`
- Headers where applicable

**Important:** Use validated data in your controllers instead of continuing to trust the original request object.

---

## 5. Sanitization

### What Is Sanitization?

Sanitization transforms or removes unwanted data to reduce the risk of unsafe input being processed or displayed.

Validation and sanitization are different.

| Validation | Sanitization |
|---|---|
| Checks whether input is acceptable | Transforms or cleans input |
| Rejects invalid values | Removes or encodes unsafe content |
| Example: Check email format | Example: Escape HTML output |

### Example of Potentially Unsafe Input

```javascript
const comment = "<script>alert('Hacked')</script>";
```

If an application inserts this string into HTML without proper handling, it can cause an XSS vulnerability.

### Escape HTML

Install:

```bash
npm install escape-html
```

Use:

```javascript
import escapeHtml from "escape-html";

const safeComment = escapeHtml(req.body.comment);
```

Result:

```text
&lt;script&gt;alert('Hacked')&lt;/script&gt;
```

### Important Sanitization Rules

- Validate input before storing it.
- Escape output according to its context.
- Use safe templating practices.
- Avoid inserting untrusted content through `innerHTML`.
- Do not assume removing HTML tags solves every XSS vulnerability.
- Preserve legitimate user content when possible.

**Important:** Sanitization is context-dependent. HTML escaping, SQL parameterization, and URL validation solve different problems.

---

## 6. SQL Injection and NoSQL Injection

### What Is SQL Injection?

SQL injection occurs when an attacker manipulates a database query through unsafe user input.

### Vulnerable SQL Example

```javascript
const query = `
  SELECT * FROM users
  WHERE email = '${req.body.email}'
`;
```

An attacker may provide specially crafted input that changes the meaning of the SQL query.

### Prevention: Parameterized Queries

Use prepared statements or parameterized queries.

Example with a MySQL-style API:

```javascript
const [users] = await db.execute(
  "SELECT * FROM users WHERE email = ?",
  [req.body.email]
);
```

The database treats the supplied value as data rather than executable SQL syntax.

### What Is NoSQL Injection?

NoSQL injection occurs when malicious input changes the meaning of a NoSQL database query.

This is particularly relevant to MongoDB applications.

### Vulnerable MongoDB Example

```javascript
const user = await User.findOne({
  email: req.body.email,
  password: req.body.password
});
```

If untrusted request objects are passed directly into queries, an attacker may attempt to inject MongoDB operators.

Example malicious JSON:

```json
{
  "email": {
    "$ne": null
  },
  "password": {
    "$ne": null
  }
}
```

### Prevention

Validate the type and format of incoming values.

```javascript
const email = req.body.email;
const password = req.body.password;

if (
  typeof email !== "string" ||
  typeof password !== "string"
) {
  return res.status(400).json({
    message: "Invalid input"
  });
}

const user = await User.findOne({ email });
```

For authentication, retrieve the user by email and compare the submitted password with the stored password hash using bcrypt.

### Additional NoSQL Security Rules

- Never pass arbitrary request objects directly to MongoDB queries.
- Allowlist query fields and operators.
- Validate ObjectIds.
- Use Mongoose schema validation.
- Keep MongoDB and Mongoose dependencies updated.
- Use database accounts with minimum required privileges.

### SQL vs NoSQL Injection

| SQL Injection | NoSQL Injection |
|---|---|
| Targets SQL query logic | Targets NoSQL query logic |
| Common in SQL databases | Common in document databases |
| Parameterized queries help prevent it | Strict input validation and controlled query construction help prevent it |
| Example: MySQL, PostgreSQL | Example: MongoDB |

---

## 7. Cross-Site Scripting (XSS)

### What Is XSS?

XSS stands for Cross-Site Scripting.

It occurs when an attacker manages to execute malicious JavaScript in another user's browser through a vulnerable website.

### Example

Imagine a comment system where users can submit comments.

An attacker submits:

```html
<script>
  alert("Your account is compromised");
</script>
```

If the application renders this content as executable HTML, the browser may execute the script.

### Types of XSS

**1. Stored XSS**

Malicious content is stored in a database and executed whenever another user views it.

**2. Reflected XSS**

Malicious input is included in an immediate server response and executed by the browser.

**3. DOM-Based XSS**

Unsafe frontend JavaScript manipulates the DOM and executes attacker-controlled content.

### How to Prevent XSS

1. Escape untrusted data before rendering HTML.
2. Avoid unsafe DOM operations such as `innerHTML`.
3. Use frameworks with automatic output escaping.
4. Apply a suitable Content Security Policy.
5. Sanitize HTML when rich HTML content is genuinely required.
6. Keep frontend dependencies updated.

### React Example

Safer:

```jsx
function Comment({ comment }) {
  return <p>{comment}</p>;
}
```

React escapes text content by default.

Riskier:

```jsx
function Comment({ comment }) {
  return (
    <div
      dangerouslySetInnerHTML={{
        __html: comment
      }}
    />
  );
}
```

Use `dangerouslySetInnerHTML` only when necessary, with correctly sanitized HTML.

**Important:** Backend sanitization alone does not guarantee XSS prevention. The frontend must render data safely too.

---

## 8. Cross-Site Request Forgery (CSRF)

### What Is CSRF?

CSRF stands for Cross-Site Request Forgery.

It occurs when an attacker tricks an authenticated user's browser into sending an unwanted request to a website where that user is already logged in.

### How CSRF Works

Consider a banking application.

1. User logs into the banking website.
2. Browser stores the authentication cookie.
3. User visits a malicious website.
4. That website tries to trigger a request to the banking application.
5. Browser may automatically attach the authentication cookie.
6. If the banking application does not verify the request, an unwanted action may occur.

### How to Prevent CSRF

- Use appropriate `SameSite` cookie settings.
- Implement CSRF tokens where required.
- Validate request origins where appropriate.
- Never use GET requests for state-changing operations.
- Require appropriate authentication and authorization.
- Use HTTPS.

### SameSite Cookies

```javascript
res.cookie("session", sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: "lax"
});
```

Possible values:

| Value | Meaning |
|---|---|
| `Strict` | Cookie is generally withheld on cross-site requests |
| `Lax` | Allows cookies in certain top-level cross-site navigations |
| `None` | Allows cross-site cookie sending; requires `Secure` |

The correct setting depends on the application's authentication and frontend architecture.

### CSRF Token Concept

The server generates a token associated with the user's session.

The frontend sends that token with state-changing requests.

The server validates it before processing the request.

Example request header:

```javascript
fetch("/api/profile", {
  method: "PATCH",
  credentials: "include",
  headers: {
    "Content-Type": "application/json",
    "X-CSRF-Token": csrfToken
  },
  body: JSON.stringify({
    name: "Rahul"
  })
});
```

The backend must verify the token. Merely sending a header does not provide protection.

### XSS vs CSRF

| XSS | CSRF |
|---|---|
| Executes malicious scripts in a user's browser | Tricks a browser into sending unwanted requests |
| Targets application content and script execution | Targets authenticated request behavior |
| Output escaping and CSP help | CSRF tokens and cookie settings help |
| Can steal or misuse accessible session information | Can perform actions using automatically attached credentials |

---

## 9. Environment Variables

### What Are Environment Variables?

Environment variables store configuration values outside application source code.

Examples:

- Server port
- Database URL
- JWT secret
- API keys
- Third-party service credentials

### Why Use Environment Variables?

Avoid hardcoding sensitive configuration into your application.

Bad practice:

```javascript
const JWT_SECRET = "my-secret-key-123";
```

Better practice:

```javascript
const JWT_SECRET = process.env.JWT_SECRET;
```

### Access Environment Variables

```javascript
console.log(process.env.PORT);
```

Environment variables are available through `process.env`.

### Example `.env` File

```env
PORT=5000

MONGODB_URI=mongodb://localhost:27017/myapp

JWT_SECRET=replace_with_a_long_random_secret

NODE_ENV=development
```

### Validate Required Variables

```javascript
const requiredEnv = [
  "PORT",
  "MONGODB_URI",
  "JWT_SECRET"
];

for (const key of requiredEnv) {
  if (!process.env[key]) {
    throw new Error(`Missing environment variable: ${key}`);
  }
}
```

This helps prevent an application from starting with missing configuration.

---

## 10. dotenv

### What Is dotenv?

`dotenv` is a Node.js package that loads variables from a `.env` file into `process.env`.

### Install

```bash
npm install dotenv
```

### Configure

At the beginning of your application entry point:

```javascript
import dotenv from "dotenv";

dotenv.config();
```

Then access the variables:

```javascript
const PORT = process.env.PORT || 5000;

const JWT_SECRET = process.env.JWT_SECRET;
```

### Complete Example

```javascript
import express from "express";
import dotenv from "dotenv";

dotenv.config();

const app = express();

app.get("/", (req, res) => {
  res.json({
    message: "Server running",
    environment: process.env.NODE_ENV
  });
});

app.listen(process.env.PORT || 5000);
```

### Important `.env` Rules

Add `.env` to `.gitignore`:

```text
node_modules/
.env
.env.*
!.env.example
```

Create `.env.example` with placeholder values:

```env
PORT=5000
MONGODB_URI=
JWT_SECRET=
NODE_ENV=development
```

Never upload actual passwords, tokens, or API keys to GitHub.

### dotenv vs Environment Variables

| dotenv | Environment Variables |
|---|---|
| Node.js package | Operating-system/process configuration |
| Loads `.env` files | Stores configuration values |
| Commonly used in development | Used in both development and production |

In production, variables can be supplied by the hosting platform or deployment environment. You do not necessarily need a `.env` file.

---

## 11. Secrets Management

### What Are Secrets?

Secrets are sensitive credentials that allow an application to access protected resources.

Examples:

- Database passwords
- JWT signing keys
- API keys
- OAuth client secrets
- Payment gateway secrets
- Private keys

### Why Is Secrets Management Important?

If an attacker obtains your secrets, they may:

- Access your database.
- Generate or forge authentication tokens if signing keys are exposed.
- Use your third-party services.
- Access private resources.
- Cause financial damage.

### Good Practices

**1. Never hardcode secrets**

```javascript
const API_KEY = process.env.API_KEY;
```

**2. Never commit secrets to GitHub**

Keep `.env` out of version control.

**3. Use strong random secrets**

Generate a cryptographically secure secret:

```javascript
import crypto from "node:crypto";

const secret = crypto.randomBytes(64).toString("hex");

console.log(secret);
```

Generate it once and store it securely. Do not generate a new JWT signing secret every time the server starts.

**4. Rotate compromised secrets**

If a secret is exposed, replace it and invalidate affected credentials or sessions where necessary.

**5. Apply least privilege**

Give each service or database user only the permissions it needs.

### Production Secrets Management

For production applications, consider:

- AWS Secrets Manager
- Google Cloud Secret Manager
- Azure Key Vault
- HashiCorp Vault
- Hosting-provider environment secrets

These systems provide centralized storage and controlled access to sensitive configuration.

---

## 12. Secure Password Storage

### Why Should Passwords Never Be Stored as Plain Text?

Suppose a database stores:

```json
{
  "email": "rahul@gmail.com",
  "password": "rahul123"
}
```

If the database is leaked, attackers can immediately read the password.

Instead, store a password hash.

### Hashing vs Encryption

| Hashing | Encryption |
|---|---|
| One-way transformation | Reversible with the correct key |
| Used for password storage | Used for protecting data that must be recovered |
| Passwords are verified by comparison | Data is decrypted when needed |

### Use bcrypt

Install:

```bash
npm install bcrypt
```

### Hash a Password During Registration

```javascript
import bcrypt from "bcrypt";

const password = "myPassword123";

const saltRounds = 12;

const hashedPassword = await bcrypt.hash(
  password,
  saltRounds
);

console.log(hashedPassword);
```

Store `hashedPassword`, never the original password.

### Verify Password During Login

```javascript
const isMatch = await bcrypt.compare(
  enteredPassword,
  user.password
);

if (!isMatch) {
  return res.status(401).json({
    message: "Invalid email or password"
  });
}
```

### Password Storage Best Practices

- Use a password-hashing algorithm such as Argon2id or bcrypt.
- Never store plain-text passwords.
- Never use MD5 or SHA-1 for password storage.
- Use unique salts; bcrypt and Argon2 handle salts as part of their design.
- Choose an appropriate work factor.
- Avoid logging passwords.
- Use secure password-reset procedures.
- Consider breached-password checks and reasonable password policies.

### Complete Password Registration Example

```javascript
import bcrypt from "bcrypt";
import User from "../models/User.js";

export const register = async (req, res) => {
  try {
    const { name, email, password } = req.body;

    const existingUser = await User.findOne({ email });

    if (existingUser) {
      return res.status(409).json({
        message: "Email already registered"
      });
    }

    const hashedPassword = await bcrypt.hash(password, 12);

    const user = await User.create({
      name,
      email,
      password: hashedPassword
    });

    res.status(201).json({
      success: true,
      message: "Registration successful",
      user: {
        id: user._id,
        name: user.name,
        email: user.email
      }
    });
  } catch (error) {
    res.status(500).json({
      message: "Registration failed"
    });
  }
};
```

Notice that the response does not return the password hash.

---

## 13. API Security Best Practices

API security protects endpoints from unauthorized access, data leaks, abuse, and malicious requests.

### 1. Use HTTPS

HTTPS encrypts communication between the client and server.

Never transmit passwords or authentication tokens over plain HTTP in production.

### 2. Implement Authentication

Verify who is making the request.

Common approaches:

- JWT
- Server-side sessions
- OAuth / OpenID Connect

### 3. Implement Authorization

Check what the authenticated user is allowed to do.

Example:

```javascript
if (req.user.role !== "admin") {
  return res.status(403).json({
    message: "Access denied"
  });
}
```

Do not rely on frontend role checks alone.

### 4. Validate Every Input

Validate:

- Request body
- URL parameters
- Query parameters
- File uploads
- Headers where relevant

### 5. Use Rate Limiting

Protect sensitive endpoints such as:

- Login
- Registration
- OTP verification
- Password reset

### 6. Use Helmet

```javascript
app.use(helmet());
```

### 7. Configure CORS Properly

Allow only trusted frontend origins where possible.

### 8. Protect Database Queries

- Use parameterized SQL queries.
- Avoid arbitrary MongoDB query objects from clients.
- Validate all query parameters.
- Use least-privilege database credentials.

### 9. Do Not Expose Sensitive Information

Avoid returning:

- Password hashes
- JWT secrets
- Database credentials
- Internal stack traces
- Private user data

### 10. Handle Errors Securely

Bad:

```javascript
res.status(500).json({
  error: error.stack
});
```

Better:

```javascript
console.error(error);

res.status(500).json({
  success: false,
  message: "Internal server error"
});
```

Keep detailed errors in protected server logs, not public API responses.

### 11. Use Request Size Limits

```javascript
app.use(
  express.json({
    limit: "10kb"
  })
);
```

Choose limits based on your API requirements. Configure upload limits separately.

### 12. Secure File Uploads

- Validate file size.
- Validate actual file type, not just the extension.
- Generate server-side filenames.
- Store uploads outside executable application paths.
- Restrict access to private uploads.
- Consider malware scanning for untrusted files.

### 13. Keep Dependencies Updated

Check for known vulnerabilities:

```bash
npm audit
```

Review the results and apply appropriate updates. Do not blindly force upgrades without checking compatibility.

### 14. Use Least Privilege

Each user, database account, API key, and service should have only the permissions it needs.

### 15. Log Security Events

Log useful events such as:

- Failed login attempts
- Suspicious request patterns
- Permission failures
- Account changes
- Administrative actions

Do not log passwords, authentication tokens, or sensitive personal data.

---

# 14. Complete Secure Express Server

Now combine the security concepts into one practical Express application.

### Install Dependencies

```bash
npm install express cors helmet express-rate-limit dotenv zod bcrypt
```

### Project Structure

```text
secure-backend/
│
├── config/
│   └── env.js
│
├── middleware/
│   ├── validate.js
│   └── errorHandler.js
│
├── schemas/
│   └── userSchema.js
│
├── routes/
│   └── userRoutes.js
│
├── .env
├── .env.example
├── .gitignore
├── server.js
└── package.json
```

### .env

```env
PORT=5000
NODE_ENV=development
JWT_SECRET=replace_with_a_long_random_secret
FRONTEND_URL=http://localhost:3000
```

### .gitignore

```text
node_modules/
.env
.env.*
!.env.example
```

### config/env.js

```javascript
const requiredVariables = [
  "JWT_SECRET",
  "FRONTEND_URL"
];

for (const variable of requiredVariables) {
  if (!process.env[variable]) {
    throw new Error(`Missing environment variable: ${variable}`);
  }
}

export default {
  port: process.env.PORT || 5000,
  frontendUrl: process.env.FRONTEND_URL,
  jwtSecret: process.env.JWT_SECRET
};
```

### schemas/userSchema.js

```javascript
import { z } from "zod";

export const createUserSchema = z.object({
  name: z.string().trim().min(2).max(50),

  email: z.string().trim().email(),

  password: z.string().min(8).max(128)
});
```

### middleware/validate.js

```javascript
const validate = (schema) => {
  return (req, res, next) => {
    const result = schema.safeParse(req.body);

    if (!result.success) {
      return res.status(400).json({
        success: false,
        errors: result.error.issues
      });
    }

    req.validatedBody = result.data;

    next();
  };
};

export default validate;
```

### routes/userRoutes.js

```javascript
import express from "express";
import bcrypt from "bcrypt";

import validate from "../middleware/validate.js";
import { createUserSchema } from "../schemas/userSchema.js";

const router = express.Router();

// Demonstration only: replace this array with MongoDB.
const users = [];

router.post(
  "/",
  validate(createUserSchema),
  async (req, res, next) => {
    try {
      const { name, email, password } = req.validatedBody;

      const existingUser = users.find(
        (user) => user.email === email
      );

      if (existingUser) {
        return res.status(409).json({
          message: "Email already exists"
        });
      }

      const hashedPassword = await bcrypt.hash(password, 12);

      const user = {
        id: users.length + 1,
        name,
        email,
        password: hashedPassword
      };

      users.push(user);

      res.status(201).json({
        success: true,
        message: "User created",
        user: {
          id: user.id,
          name: user.name,
          email: user.email
        }
      });
    } catch (error) {
      next(error);
    }
  }
);

export default router;
```

### middleware/errorHandler.js

```javascript
const errorHandler = (error, req, res, next) => {
  console.error(error);

  res.status(500).json({
    success: false,
    message: "Internal server error"
  });
};

export default errorHandler;
```

### server.js

```javascript
import express from "express";
import cors from "cors";
import helmet from "helmet";
import dotenv from "dotenv";
import { rateLimit } from "express-rate-limit";

import env from "./config/env.js";
import userRoutes from "./routes/userRoutes.js";
import errorHandler from "./middleware/errorHandler.js";

dotenv.config();

const app = express();

app.use(helmet());

app.use(
  cors({
    origin: env.frontendUrl,
    credentials: true
  })
);

app.use(
  express.json({
    limit: "10kb"
  })
);

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8",
  legacyHeaders: false
});

app.use("/api", limiter);

app.get("/", (req, res) => {
  res.json({
    message: "Secure Backend API"
  });
});

app.use("/api/users", userRoutes);

app.use(errorHandler);

app.listen(env.port, () => {
  console.log(`Server running on port ${env.port}`);
});
```

**Important implementation note:** Load dotenv before importing modules that read environment variables. Static ES module imports are evaluated before the importing module's body executes. For a robust version of this example, load dotenv with Node's `--env-file` option or initialize dotenv in a dedicated entry point before dynamically importing application modules.

This mini project demonstrates security middleware and validation. Its in-memory user array is not persistent, and it is not a complete production authentication system.

---

# 15. Important Interview Questions

## Beginner Level

**1. What is backend security?**

Backend security protects APIs, servers, databases, and application data from unauthorized access and attacks.

**2. What is CORS?**

CORS is a browser mechanism that allows servers to specify which origins can access their resources.

**3. What is Helmet.js?**

Helmet is Express middleware that sets HTTP security headers.

**4. What is rate limiting?**

Rate limiting restricts the number of requests a client can make within a specified period.

**5. What is input validation?**

Input validation checks whether incoming data follows expected rules and formats.

**6. What is sanitization?**

Sanitization transforms or cleans input to reduce unsafe data handling.

## Intermediate Level

**7. What is SQL injection?**

SQL injection is an attack in which malicious input changes the meaning of a SQL query.

**8. What is NoSQL injection?**

NoSQL injection manipulates NoSQL database query logic through unsafe user input.

**9. What is XSS?**

XSS is a vulnerability that allows malicious scripts to execute in another user's browser.

**10. What is CSRF?**

CSRF tricks an authenticated user's browser into sending unwanted requests to an application.

**11. What is the difference between XSS and CSRF?**

XSS involves executing malicious scripts in a browser, while CSRF abuses authenticated browser requests.

**12. What is dotenv?**

dotenv is a Node.js package that loads variables from `.env` files into `process.env`.

**13. Why should passwords be hashed?**

Hashing prevents stored passwords from being directly readable if the database is exposed.

**14. What is the difference between hashing and encryption?**

Hashing is designed to be one-way, whereas encryption is reversible with the correct key.

## Advanced Level

**15. Why is CORS not an authentication mechanism?**

CORS controls browser access to cross-origin responses. It does not verify the identity or permissions of API clients.

**16. Why should rate limiting be applied to login routes?**

It helps reduce brute-force attacks and repeated password-guessing attempts.

**17. What is Content Security Policy?**

CSP is an HTTP security policy that restricts where a browser can load resources and execute scripts.

**18. What is the SameSite cookie attribute?**

It controls when browsers send cookies in cross-site contexts and can help reduce CSRF risks.

**19. Why should secrets not be committed to GitHub?**

Publicly exposed secrets can allow attackers to access databases, APIs, and other protected services.

**20. What is least privilege?**

Least privilege means granting users and services only the permissions required to perform their tasks.

**21. What is the difference between validation and sanitization?**

Validation determines whether input is acceptable; sanitization transforms or cleans data.

**22. Why is HTTPS important?**

HTTPS encrypts communication and helps protect credentials and other data in transit.

**23. Why should MongoDB query objects not come directly from `req.body`?**

Untrusted query objects may contain operators that alter query behavior and create NoSQL injection vulnerabilities.

**24. Is Helmet enough to secure an Express application?**

No. It provides security headers but must be combined with validation, authentication, authorization, rate limiting, and other protections.

**25. Why should production secrets be rotated?**

Rotation limits the impact of compromised credentials and allows old secrets to be invalidated.

---

# 16. Practical Assignments

## Beginner

- [ ] Install and configure Helmet.
- [ ] Configure CORS for a specific frontend origin.
- [ ] Add rate limiting to your Express API.
- [ ] Install Zod.
- [ ] Validate registration request data.
- [ ] Configure dotenv.
- [ ] Add `.env` to `.gitignore`.
- [ ] Hash passwords using bcrypt.

## Intermediate

- [ ] Create reusable validation middleware.
- [ ] Add separate rate limits for login and password reset.
- [ ] Configure HTTP-only cookies.
- [ ] Implement safe error handling.
- [ ] Protect MongoDB queries from NoSQL injection.
- [ ] Configure a Content Security Policy.
- [ ] Implement a CSRF protection strategy for cookie-authenticated state-changing routes.
- [ ] Add security event logging.

## Advanced

- [ ] Build a complete secure authentication API.
- [ ] Implement access-token and refresh-token security.
- [ ] Add role-based authorization.
- [ ] Configure distributed rate limiting with Redis.
- [ ] Implement password reset with secure one-time tokens.
- [ ] Add secure file-upload validation.
- [ ] Test the API for common OWASP vulnerabilities.
- [ ] Perform a dependency security audit.
- [ ] Deploy the application using production environment secrets.

---

# 17. Quick Revision Cheat Sheet

| Concept | Purpose / Tool |
|---|---|
| CORS | Control browser cross-origin access |
| Helmet | HTTP security headers |
| Rate Limiting | Restrict excessive requests |
| Input Validation | Check incoming data |
| Sanitization | Clean or transform data |
| SQL Injection | Prevent with parameterized queries |
| NoSQL Injection | Validate inputs and construct safe queries |
| XSS | Prevent unsafe script execution |
| CSRF | Protect authenticated browser requests |
| Environment Variables | Store application configuration |
| dotenv | Load `.env` files |
| Secrets Management | Secure sensitive credentials |
| bcrypt | Password hashing |
| HTTPS | Encrypt communication |
| Zod | Input validation |
| express-rate-limit | Request rate limiting |
| Redis | Shared rate-limit storage |

### Important Packages

```bash
npm install cors
npm install helmet
npm install express-rate-limit
npm install zod
npm install dotenv
npm install bcrypt
npm install escape-html
```

### Important Code Snippets

```javascript
// Helmet
app.use(helmet());

// CORS
app.use(cors({
  origin: "http://localhost:3000"
}));

// Rate limiting
app.use(rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 100
}));

// Request size limit
app.use(express.json({
  limit: "10kb"
}));

// Environment variables
const secret = process.env.JWT_SECRET;

// Password hashing
const hash = await bcrypt.hash(password, 12);

// Password verification
const match = await bcrypt.compare(password, hash);

// SQL parameterization
await db.execute(
  "SELECT * FROM users WHERE email = ?",
  [email]
);
```

---

# 18. Module 10 Completion Checklist

Before moving to the next module, make sure you can:

- [ ] Explain CORS and configure allowed origins.
- [ ] Configure Helmet.js.
- [ ] Implement rate limiting.
- [ ] Validate request data using Zod.
- [ ] Understand sanitization and output escaping.
- [ ] Explain SQL injection and its prevention.
- [ ] Explain NoSQL injection and its prevention.
- [ ] Understand XSS and CSRF.
- [ ] Configure environment variables.
- [ ] Use dotenv correctly.
- [ ] Understand production secrets management.
- [ ] Store passwords securely using bcrypt or Argon2id.
- [ ] Implement common API security practices.
- [ ] Build a security-conscious Express backend.

## Final Practical Goal

Take your existing Student Management API or authentication project and secure it by implementing:

1. Helmet.js
2. CORS allowlisting
3. Rate limiting
4. Zod validation
5. Secure password hashing
6. Safe MongoDB query construction
7. HTTP-only cookie configuration where applicable
8. CSRF protection where applicable
9. Environment variable management
10. Secure error handling

**Remember:** Security is not a single package or middleware. It is a combination of secure coding, correct configuration, access control, dependency maintenance, and continuous testing.