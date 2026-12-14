# Module 9: Authentication and Authorization

## 1. Authentication vs Authorization

Authentication and authorization are two fundamental concepts in backend security.

### What Is Authentication?

Authentication verifies the identity of a user.

It answers:

**Who are you?**

Example:
- User enters email and password.
- Backend checks whether the account exists.
- Backend verifies the password.
- If valid, the user is authenticated.

Common authentication methods:
- Email and password.
- OTP verification.
- JWT-based authentication.
- Session-based authentication.
- Google login.
- GitHub login.
- Biometric authentication.

### What Is Authorization?

Authorization determines what an authenticated user is allowed to access or perform.

It answers:

**What are you allowed to do?**

Example:

| User | Permission |
|---|---|
| Guest | View public pages |
| Student | View notes and personal profile |
| Teacher | Upload study materials |
| Admin | Manage users and resources |

### Authentication vs Authorization

| Authentication | Authorization |
|---|---|
| Verifies identity | Checks permissions |
| Happens first | Happens after authentication |
| Checks login credentials | Checks roles and access rules |
| Example: Login | Example: Admin dashboard access |

### Real-World Example

Imagine a college management system.

1. Student logs in using email and password.
2. Backend verifies the credentials.
3. Backend identifies the user as a student.
4. Student requests the admin dashboard.
5. Backend checks the user's role.
6. Access is denied because the student is not an admin.

**Remember:** Authentication confirms identity; authorization controls access.

---

## 2. Password Hashing

When a user registers, the application must store their password securely.

Never store passwords as plain text.

### What Is Plain-Text Password Storage?

Suppose a user registers with:

```text
Email: rahul@gmail.com
Password: rahul123
```

An insecure database might store:

```json
{
  "email": "rahul@gmail.com",
  "password": "rahul123"
}
```

If someone gains access to the database, the original passwords are exposed.

### What Is Password Hashing?

Hashing converts a password into a derived value using a one-way cryptographic algorithm.

Example:

```text
Original password:
rahul123

Hashed password:
$2b$12$...
```

The original password should not be recoverable from the stored hash.

During login:

1. User enters their password.
2. Backend retrieves the stored password hash.
3. Password verification compares the entered password with the hash.
4. If they match, login succeeds.

### Hashing vs Encryption

| Hashing | Encryption |
|---|---|
| Designed to be one-way | Designed to be reversible with a key |
| No decryption operation | Can be decrypted with the correct key |
| Used for password storage | Used for protecting recoverable data |
| Example: bcrypt | Example: AES |

### Why Not Use MD5 or SHA-256 for Passwords?

General-purpose hashing algorithms such as MD5 and SHA-256 are too fast for password storage.

Attackers can test large numbers of password guesses quickly.

Use dedicated password-hashing algorithms such as:
- bcrypt
- Argon2id
- scrypt

For this module, we will use bcrypt.

---

## 3. bcrypt

bcrypt is a password-hashing algorithm designed to make password guessing computationally expensive.

It supports:
- Password hashing.
- Salt generation.
- Password comparison.
- Configurable computational cost.

### Install bcrypt

```bash
npm install bcrypt
```

### Hash a Password

```javascript
import bcrypt from "bcrypt";

const password = "rahul123";

const saltRounds = 12;

const hashedPassword = await bcrypt.hash(
  password,
  saltRounds
);

console.log(hashedPassword);
```

### What Is Salt?

A salt is a random value added during password hashing.

It ensures that identical passwords do not produce identical hashes when independently hashed.

bcrypt generates and stores the salt information as part of its resulting hash.

### Compare Passwords

During login, use `bcrypt.compare()`.

```javascript
import bcrypt from "bcrypt";

const enteredPassword = "rahul123";

const storedHash = "$2b$12$...";

const isMatch = await bcrypt.compare(
  enteredPassword,
  storedHash
);

console.log(isMatch);
```

Output:

```javascript
true
```

If the password is incorrect:

```javascript
false
```

### Hashing vs Comparing

| Method | Purpose |
|---|---|
| `bcrypt.hash()` | Creates a password hash |
| `bcrypt.compare()` | Checks a password against a hash |
| `bcrypt.genSalt()` | Generates a salt |

### Important Security Rules

- Never store plain-text passwords.
- Never return password hashes in API responses.
- Never log passwords.
- Use asynchronous bcrypt methods in server applications.
- Choose a suitable work factor and benchmark it for your deployment.
- Consider Argon2id for new systems where appropriate.

---

## 4. JSON Web Token (JWT)

JWT stands for JSON Web Token.

It is a compact token format commonly used to transfer claims between a client and server.

JWT is frequently used for stateless authentication.

### Why Do We Need JWT?

After login, the backend needs a way to recognize the user in subsequent requests.

One approach is to issue a token.

The client sends this token when requesting protected resources.

### JWT Structure

A JWT contains three parts:

```text
HEADER.PAYLOAD.SIGNATURE
```

Example:

```text
xxxxx.yyyyy.zzzzz
```

### A. Header

Contains metadata about the token, such as its signing algorithm and token type.

Example:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### B. Payload

Contains claims about the user or token.

Example:

```json
{
  "userId": "12345",
  "role": "student"
}
```

### C. Signature

The signature is used to verify that the token was signed by a trusted party and has not been modified.

### JWT Working Flow

```text
User Login
    |
    v
Backend Verifies Credentials
    |
    v
Backend Creates JWT
    |
    v
JWT Sent to Client
    |
    v
Client Sends JWT With Request
    |
    v
Backend Verifies JWT
    |
    v
Protected Resource Access
```

### Install JWT Package

```bash
npm install jsonwebtoken
```

### Generate a JWT

```javascript
import jwt from "jsonwebtoken";

const token = jwt.sign(
  {
    userId: "12345",
    role: "student"
  },
  process.env.JWT_SECRET,
  {
    expiresIn: "15m"
  }
);

console.log(token);
```

### Verify a JWT

```javascript
import jwt from "jsonwebtoken";

const decoded = jwt.verify(
  token,
  process.env.JWT_SECRET
);

console.log(decoded);
```

If the token is invalid or expired, verification throws an error.

### Important JWT Security Rules

- Keep signing secrets in environment variables.
- Use strong, randomly generated secrets.
- Always verify tokens on the backend.
- Set token expiration.
- Explicitly restrict accepted signing algorithms where appropriate.
- Never put passwords or sensitive personal information in JWT payloads.
- Remember that a signed JWT is not automatically encrypted.

Anyone who possesses a normal signed JWT can generally decode its header and payload. Signing protects integrity, not confidentiality.

---

## 5. Access Tokens

An access token is a credential used to access protected APIs.

After successful login, the server issues an access token.

The client sends it when requesting protected resources.

### Example

```text
GET /api/profile
Authorization: Bearer ACCESS_TOKEN
```

### Access Token Flow

1. User logs in.
2. Backend verifies credentials.
3. Backend generates an access token.
4. Client stores the token according to the application's security design.
5. Client sends it with protected API requests.
6. Backend verifies it.
7. Backend returns the requested data.

### Access Token Example

```javascript
const accessToken = jwt.sign(
  {
    userId: user._id,
    role: user.role
  },
  process.env.ACCESS_TOKEN_SECRET,
  {
    expiresIn: "15m"
  }
);
```

### Why Should Access Tokens Have Short Expiration?

If an access token is stolen, an attacker may use it until it expires or is otherwise invalidated.

Shorter lifetimes reduce the exposure window.

An access token is not automatically invalidated just because a user logs out. The application needs an appropriate revocation strategy if immediate invalidation is required.

---

## 6. Refresh Tokens

A refresh token is a credential used to obtain a new access token without asking the user to log in again.

### Why Do We Need Refresh Tokens?

Suppose:

- Access token expires after 15 minutes.
- User is working on an application.
- The access token expires.
- The user should not have to enter their password every 15 minutes.

A refresh token allows the backend to issue a new access token after validating the refresh token.

### Access Token vs Refresh Token

| Access Token | Refresh Token |
|---|---|
| Used to access APIs | Used to obtain new access tokens |
| Short-lived | Longer-lived |
| Sent with protected API requests | Sent only to refresh endpoint |
| Limited permissions | Used for token renewal |
| Usually 5–15 minutes in examples | Lifetime depends on security policy |

These are illustrative lifetimes, not universal requirements.

### Refresh Token Flow

```text
User Logs In
    |
    v
Access Token + Refresh Token
    |
    v
Access Token Expires
    |
    v
Client Calls Refresh Endpoint
    |
    v
Backend Verifies Refresh Token
    |
    v
New Access Token Issued
    |
    v
User Continues Working
```

### Generate Both Tokens

```javascript
import jwt from "jsonwebtoken";

const generateTokens = (user) => {
  const accessToken = jwt.sign(
    {
      userId: user._id,
      role: user.role
    },
    process.env.ACCESS_TOKEN_SECRET,
    {
      expiresIn: "15m"
    }
  );

  const refreshToken = jwt.sign(
    {
      userId: user._id,
      tokenVersion: user.tokenVersion
    },
    process.env.REFRESH_TOKEN_SECRET,
    {
      expiresIn: "7d"
    }
  );

  return {
    accessToken,
    refreshToken
  };
};
```

### Important Refresh Token Security

A production application should:

- Store refresh tokens securely.
- Prefer storing a hash of each refresh token in the database.
- Rotate refresh tokens when they are used.
- Detect reuse of previously rotated tokens.
- Revoke tokens during logout or suspicious activity.
- Use appropriate expiration and session management.

Do not blindly issue new access tokens from any unverified refresh token.

---

## 7. Cookies

A cookie is a small piece of data stored by the browser for a website.

The browser can automatically send matching cookies with subsequent HTTP requests.

Cookies are commonly used for:
- Authentication.
- Session identification.
- User preferences.
- Shopping cart identifiers.

### How Cookies Work

```text
Browser Sends Request
        |
        v
Server Sends Set-Cookie Header
        |
        v
Browser Stores Cookie
        |
        v
Browser Sends Cookie With Matching Requests
        |
        v
Server Reads Cookie
```

### Example Server Response

```http
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Lax
```

### Install Cookie Parser

```bash
npm install cookie-parser
```

### Configure Express

```javascript
import cookieParser from "cookie-parser";

app.use(cookieParser());
```

### Set a Cookie

```javascript
app.get("/set-cookie", (req, res) => {
  res.cookie("username", "Rahul", {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    maxAge: 60 * 60 * 1000
  });

  res.send("Cookie created");
});
```

### Read a Cookie

```javascript
app.get("/get-cookie", (req, res) => {
  const username = req.cookies.username;

  res.json({
    username
  });
});
```

### Delete a Cookie

```javascript
app.get("/clear-cookie", (req, res) => {
  res.clearCookie("username", {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax"
  });

  res.send("Cookie cleared");
});
```

Cookie deletion should use matching cookie scope settings, especially `path` and `domain` when those were specified.

---

## 8. HTTP-Only Cookies

An HTTP-only cookie is a cookie that JavaScript running in the browser cannot read through `document.cookie`.

Example:

```javascript
res.cookie("refreshToken", token, {
  httpOnly: true,
  secure: true,
  sameSite: "strict",
  maxAge: 7 * 24 * 60 * 60 * 1000
});
```

### Why Use HTTP-Only Cookies?

Suppose an attacker exploits an XSS vulnerability.

If a token is stored in a JavaScript-accessible location, malicious JavaScript may be able to read it.

HTTP-only cookies prevent JavaScript from directly reading that cookie.

### Important Cookie Options

| Option | Purpose |
|---|---|
| `httpOnly` | Prevents JavaScript access |
| `secure` | Sends cookie only over HTTPS |
| `sameSite` | Controls cross-site cookie sending |
| `maxAge` | Defines cookie lifetime |
| `expires` | Sets expiration date |
| `path` | Controls URL path scope |
| `domain` | Controls domain scope |

### Important: HTTP-Only Does Not Prevent CSRF

Cookies are automatically attached to matching requests.

Therefore, cookie-based authentication must also consider Cross-Site Request Forgery (CSRF).

Useful protections include:

- Appropriate `SameSite` settings.
- CSRF tokens where needed.
- Origin and Referer validation for sensitive requests.
- Restricting credentialed CORS to trusted origins.

`SameSite=None` requires `Secure` and should only be used when cross-site cookies are genuinely needed.

### localStorage vs HTTP-Only Cookies

| localStorage | HTTP-Only Cookie |
|---|---|
| Accessible to JavaScript | Not accessible to JavaScript |
| Automatically sent? No | Yes, for matching requests |
| Vulnerable to token theft through XSS | Helps prevent direct token reading through XSS |
| Requires manual authorization header | Browser handles cookie sending |
| Does not automatically solve CSRF | Requires CSRF protection |

Neither storage approach eliminates all security risks. Protect the application against XSS and CSRF according to the chosen architecture.

---

## 9. Sessions

A session is a way to maintain a user's authenticated state across multiple HTTP requests.

In traditional session-based authentication, the server stores session information and gives the browser a session ID.

### How Session Authentication Works

```text
User Login
    |
    v
Server Verifies Credentials
    |
    v
Server Creates Session
    |
    v
Session Stored on Server
    |
    v
Session ID Sent in Cookie
    |
    v
Browser Sends Session ID
    |
    v
Server Finds Session
    |
    v
User Authenticated
```

### Install Express Session

```bash
npm install express-session
```

### Configure Session

```javascript
import session from "express-session";

app.use(
  session({
    name: "sessionId",
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
      httpOnly: true,
      secure: process.env.NODE_ENV === "production",
      sameSite: "lax",
      maxAge: 60 * 60 * 1000
    }
  })
);
```

The default MemoryStore is not suitable for production. Use a persistent session store such as a Redis-backed or MongoDB-backed store.

### Create a Session During Login

```javascript
app.post("/login", async (req, res) => {
  // Verify the user's credentials first.

  req.session.userId = "USER_ID";

  res.json({
    message: "Login successful"
  });
});
```

### Access Session Information

```javascript
app.get("/profile", (req, res) => {
  if (!req.session.userId) {
    return res.status(401).json({
      message: "Please login"
    });
  }

  res.json({
    userId: req.session.userId
  });
});
```

### Destroy Session During Logout

```javascript
app.post("/logout", (req, res, next) => {
  req.session.destroy((error) => {
    if (error) {
      return next(error);
    }

    res.clearCookie("sessionId");

    res.json({
      message: "Logged out successfully"
    });
  });
});
```

### Sessions vs JWT

| Sessions | JWT |
|---|---|
| Server stores session state | Token contains signed claims |
| Browser sends session ID | Client sends token or cookie |
| Server can invalidate session centrally | Stateless access tokens need additional revocation strategy |
| Requires session storage | Requires secure token management |
| Common in traditional web apps | Common in APIs and distributed systems |

JWT and sessions are not mutually exclusive concepts. Applications can combine signed tokens with server-side session or refresh-token records.

---

## 10. Role-Based Access Control (RBAC)

RBAC stands for Role-Based Access Control.

It controls what users can do based on their assigned roles.

### Example Roles

| Role | Permissions |
|---|---|
| Student | View notes, manage own profile |
| Teacher | Upload notes, manage assigned content |
| Admin | Manage users and all resources |

### Define Roles in a User Schema

```javascript
const userSchema = new mongoose.Schema({
  name: String,

  email: {
    type: String,
    required: true,
    unique: true
  },

  password: {
    type: String,
    required: true,
    select: false
  },

  role: {
    type: String,
    enum: ["student", "teacher", "admin"],
    default: "student"
  }
});
```

### Authorization Middleware

```javascript
export const authorizeRoles = (...allowedRoles) => {
  return (req, res, next) => {
    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        message: "Access denied"
      });
    }

    next();
  };
};
```

### Use RBAC in Routes

```javascript
router.get(
  "/admin/dashboard",
  authenticateUser,
  authorizeRoles("admin"),
  adminDashboard
);

router.post(
  "/notes",
  authenticateUser,
  authorizeRoles("teacher", "admin"),
  uploadNotes
);
```

### Important Security Rule

Never allow users to choose or change their own privileged role during public registration.

For example, a user must not be able to send:

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "password": "password123",
  "role": "admin"
}
```

Public registration should assign a safe default role on the server.

Admin privileges should be granted only through a trusted administrative process.

---

## 11. Protected Routes

A protected route is an API endpoint that requires authentication.

Example:

```text
GET /api/profile
```

Only authenticated users should access this endpoint.

### Authentication Middleware

Create `middleware/authMiddleware.js`:

```javascript
import jwt from "jsonwebtoken";

export const authenticateUser = (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;

    if (!authHeader || !authHeader.startsWith("Bearer ")) {
      return res.status(401).json({
        message: "Authentication required"
      });
    }

    const token = authHeader.split(" ")[1];

    const decoded = jwt.verify(
      token,
      process.env.ACCESS_TOKEN_SECRET,
      {
        algorithms: ["HS256"]
      }
    );

    req.user = {
      userId: decoded.userId,
      role: decoded.role
    };

    next();
  } catch (error) {
    return res.status(401).json({
      message: "Invalid or expired token"
    });
  }
};
```

This example assumes that tokens are signed using HS256. The accepted algorithm must match the algorithm used by your application.

### Create a Protected Route

```javascript
router.get(
  "/profile",
  authenticateUser,
  (req, res) => {
    res.json({
      message: "Welcome to your profile",
      user: req.user
    });
  }
);
```

### Authentication vs Authorization Middleware

```text
Request
   |
   v
authenticateUser
   |
   |-- Invalid token --> 401 Unauthorized
   |
   v
authorizeRoles
   |
   |-- Insufficient permission --> 403 Forbidden
   |
   v
Controller
   |
   v
Response
```

### HTTP Status Codes

| Status | Meaning |
|---|---|
| 200 | Request successful |
| 201 | Resource created |
| 400 | Bad request |
| 401 | Authentication required or invalid |
| 403 | Authenticated but not permitted |
| 404 | Resource not found |
| 500 | Internal server error |

---

## 12. User Registration

Registration allows a new user to create an account.

### Registration Workflow

1. Client sends name, email, and password.
2. Backend validates input.
3. Backend checks whether the email already exists.
4. Backend hashes the password using bcrypt.
5. Backend creates the user in MongoDB.
6. Backend returns a safe user response.

### User Model

Create `models/User.js`:

```javascript
import mongoose from "mongoose";

const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: true,
      trim: true
    },

    email: {
      type: String,
      required: true,
      unique: true,
      lowercase: true,
      trim: true
    },

    password: {
      type: String,
      required: true,
      minlength: 8,
      select: false
    },

    role: {
      type: String,
      enum: ["student", "teacher", "admin"],
      default: "student"
    }
  },
  {
    timestamps: true
  }
);

const User = mongoose.model("User", userSchema);

export default User;
```

### Registration Controller

Create `controllers/authController.js`:

```javascript
import User from "../models/User.js";
import bcrypt from "bcrypt";

export const register = async (req, res) => {
  try {
    const { name, email, password } = req.body;

    if (!name || !email || !password) {
      return res.status(400).json({
        message: "All fields are required"
      });
    }

    if (password.length < 8) {
      return res.status(400).json({
        message: "Password must be at least 8 characters"
      });
    }

    const normalizedEmail = email.trim().toLowerCase();

    const existingUser = await User.findOne({
      email: normalizedEmail
    });

    if (existingUser) {
      return res.status(409).json({
        message: "Email already registered"
      });
    }

    const hashedPassword = await bcrypt.hash(password, 12);

    const user = await User.create({
      name,
      email: normalizedEmail,
      password: hashedPassword
    });

    res.status(201).json({
      message: "Registration successful",
      user: {
        id: user._id,
        name: user.name,
        email: user.email,
        role: user.role
      }
    });
  } catch (error) {
    if (error.code === 11000) {
      return res.status(409).json({
        message: "Email already registered"
      });
    }

    res.status(500).json({
      message: "Registration failed"
    });
  }
};
```

**Important:** This is a learning example. Production registration should also include rate limiting, robust input validation, email verification, and appropriate handling of database errors.

---

## 13. User Login

Login verifies the user's credentials and establishes an authenticated state.

### Login Workflow

```text
User Enters Email and Password
          |
          v
Backend Finds User
          |
          v
Backend Retrieves Password Hash
          |
          v
bcrypt.compare()
          |
          |-- Incorrect --> Reject Login
          |
          v
Generate Access Token
          |
          v
Send Authentication Response
```

### Login Controller

Add to `controllers/authController.js`:

```javascript
import jwt from "jsonwebtoken";
import bcrypt from "bcrypt";
import User from "../models/User.js";

export const login = async (req, res) => {
  try {
    const { email, password } = req.body;

    if (!email || !password) {
      return res.status(400).json({
        message: "Email and password are required"
      });
    }

    const user = await User.findOne({
      email: email.trim().toLowerCase()
    }).select("+password");

    if (!user) {
      return res.status(401).json({
        message: "Invalid email or password"
      });
    }

    const isMatch = await bcrypt.compare(
      password,
      user.password
    );

    if (!isMatch) {
      return res.status(401).json({
        message: "Invalid email or password"
      });
    }

    const accessToken = jwt.sign(
      {
        userId: user._id,
        role: user.role
      },
      process.env.ACCESS_TOKEN_SECRET,
      {
        expiresIn: "15m",
        algorithm: "HS256"
      }
    );

    res.status(200).json({
      message: "Login successful",
      accessToken,
      user: {
        id: user._id,
        name: user.name,
        email: user.email,
        role: user.role
      }
    });
  } catch (error) {
    res.status(500).json({
      message: "Login failed"
    });
  }
};
```

This example returns the access token in JSON to demonstrate the concept. For a browser application, a safer architecture often keeps access tokens in memory and stores refresh tokens in secure HTTP-only cookies.

---

## 14. Password Reset

Password reset allows a user to recover account access if they forget their password.

A secure reset process uses a short-lived, single-use token.

### Password Reset Workflow

```text
User Requests Password Reset
          |
          v
Backend Generates Random Token
          |
          v
Backend Stores Token Hash
          |
          v
Reset Link Sent to Email
          |
          v
User Opens Reset Link
          |
          v
Backend Verifies Token
          |
          v
User Enters New Password
          |
          v
New Password Hashed
          |
          v
Password Updated
          |
          v
Reset Token Invalidated
```

### Generate a Secure Random Token

Use Node.js crypto instead of creating a predictable token.

```javascript
import crypto from "crypto";

const resetToken = crypto.randomBytes(32).toString("hex");

const resetTokenHash = crypto
  .createHash("sha256")
  .update(resetToken)
  .digest("hex");
```

Store `resetTokenHash` and its expiry in the database.

Send the original `resetToken` to the user through a secure email link.

### Example User Schema Fields

```javascript
resetPasswordToken: {
  type: String,
  select: false
},

resetPasswordExpires: {
  type: Date,
  select: false
}
```

### Verify Reset Token

```javascript
const tokenHash = crypto
  .createHash("sha256")
  .update(tokenFromUrl)
  .digest("hex");

const user = await User.findOne({
  resetPasswordToken: tokenHash,
  resetPasswordExpires: {
    $gt: Date.now()
  }
}).select("+resetPasswordToken +resetPasswordExpires");
```

If no user is found, the token is invalid or expired.

After successful verification:

```javascript
const hashedPassword = await bcrypt.hash(newPassword, 12);

user.password = hashedPassword;
user.resetPasswordToken = undefined;
user.resetPasswordExpires = undefined;

await user.save();
```

### Password Reset Security

- Use cryptographically random tokens.
- Store only token hashes.
- Set short expiration periods.
- Make tokens single-use.
- Do not reveal whether an email address exists.
- Invalidate existing sessions or refresh tokens after a password change.
- Send confirmation notifications after successful resets.

---

## 15. Email Verification

Email verification confirms that the user has access to the email address used during registration.

### Why Is Email Verification Needed?

It helps:
- Reduce fake accounts.
- Confirm ownership of an email address.
- Support account recovery.
- Improve account security.

### Email Verification Workflow

```text
User Registers
      |
      v
Account Created as Unverified
      |
      v
Verification Token Generated
      |
      v
Verification Email Sent
      |
      v
User Clicks Verification Link
      |
      v
Backend Validates Token
      |
      v
emailVerified = true
      |
      v
Account Verified
```

### User Schema Fields

```javascript
emailVerified: {
  type: Boolean,
  default: false
},

emailVerificationToken: {
  type: String,
  select: false
},

emailVerificationExpires: {
  type: Date,
  select: false
}
```

### Generate a Verification Token

```javascript
import crypto from "crypto";

const verificationToken = crypto
  .randomBytes(32)
  .toString("hex");

const verificationTokenHash = crypto
  .createHash("sha256")
  .update(verificationToken)
  .digest("hex");
```

Store the hash and expiration time in the database.

Send the original token through an email verification link.

### Verify Email

After validating the token:

```javascript
user.emailVerified = true;
user.emailVerificationToken = undefined;
user.emailVerificationExpires = undefined;

await user.save();
```

### Important

Email verification tokens should:
- Be random and difficult to guess.
- Have an expiration time.
- Be single-use.
- Be stored as hashes.
- Be invalidated after successful verification.

---

## 16. OAuth Basics

OAuth is an authorization framework that allows applications to obtain limited access to resources without directly handling another service's password.

For example, a user can sign in to an application using a Google or GitHub account.

In common login implementations, **OpenID Connect (OIDC)** is used for authentication on top of OAuth 2.0.

### What Is Social Login?

Instead of creating a new password, a user can choose:

- Continue with Google.
- Continue with GitHub.

The external provider verifies the user and returns an identity assertion or authorization result.

### OAuth Login Flow

```text
User Clicks Continue With Google
            |
            v
Application Redirects to Google
            |
            v
User Authenticates With Google
            |
            v
Google Redirects Back to Application
            |
            v
Backend Validates Provider Response
            |
            v
Backend Finds or Creates User
            |
            v
Application Creates Its Own Session
            |
            v
User Logged In
```

### OAuth 2.0 Important Terms

| Term | Meaning |
|---|---|
| Resource Owner | User who owns the account or data |
| Client | Application requesting access |
| Authorization Server | Server that issues authorization tokens |
| Resource Server | Server hosting protected resources |
| Access Token | Credential used to access permitted resources |
| Authorization Code | Temporary code exchanged for tokens |
| Redirect URI | URL to which the provider sends the user back |
| Scope | Permissions requested by the application |

### Google OAuth

Typical implementation steps:

1. Create a project in Google Cloud Console.
2. Configure the OAuth consent screen.
3. Create OAuth client credentials.
4. Configure authorized redirect URIs.
5. Store client ID and secret in `.env`.
6. Integrate an OAuth library or provider SDK.
7. Verify the provider response on the backend.
8. Create or find the local user.
9. Establish your application's own session.

### GitHub OAuth

Typical implementation:

1. Open GitHub Developer Settings.
2. Create a new OAuth App.
3. Configure the application homepage and callback URL.
4. Obtain client ID and client secret.
5. Configure the backend OAuth flow.
6. Exchange the authorization code securely.
7. Retrieve the authenticated GitHub account.
8. Find or create the local user.
9. Establish an application session.

### OAuth vs Normal Login

| Normal Login | OAuth Login |
|---|---|
| User enters application credentials | User authenticates with an external provider |
| Application verifies password | Provider verifies identity or authorization |
| Application manages password hashing | Provider manages its own credentials |
| Application issues its session or token | Application should still establish its own session |

### Important OAuth Security Rules

- Use Authorization Code Flow with PKCE where appropriate.
- Validate redirect URIs.
- Validate `state` to protect against CSRF in the authorization flow.
- Validate OIDC ID tokens, including issuer, audience, signature, and nonce when applicable.
- Keep client secrets on the backend.
- Never trust arbitrary profile data supplied by the frontend.
- Request only necessary scopes.

---

# 17. Complete Authentication Project

Now combine the important concepts into a practical authentication backend.

### Project Features

- User registration.
- User login.
- Password hashing with bcrypt.
- JWT access tokens.
- Authentication middleware.
- Protected profile route.
- Role-based access control.
- Logout from the client-side access-token example.

This is a learning implementation using short-lived access tokens. Refresh-token rotation, password reset, email verification, and OAuth should be added as separate production features.

### Project Structure

```text
auth-backend/
│
├── config/
│   └── db.js
│
├── controllers/
│   └── authController.js
│
├── middleware/
│   └── authMiddleware.js
│
├── models/
│   └── User.js
│
├── routes/
│   └── authRoutes.js
│
├── .env
├── .gitignore
├── server.js
└── package.json
```

### Step 1: Install Dependencies

```bash
npm init -y

npm install express mongoose dotenv bcrypt jsonwebtoken

npm install --save-dev nodemon
```

### Step 2: Configure package.json

```json
{
  "type": "module",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  }
}
```

### Step 3: Create `.env`

```env
PORT=5000

MONGODB_URI=your_mongodb_connection_string

ACCESS_TOKEN_SECRET=your_long_random_secret
```

Generate a strong secret using a secure random generator. Never use the example placeholder as a real secret.

### Step 4: Create `config/db.js`

```javascript
import mongoose from "mongoose";

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGODB_URI);

    console.log("MongoDB Connected");
  } catch (error) {
    console.error("Database connection failed:", error.message);
    process.exit(1);
  }
};

export default connectDB;
```

### Step 5: Create `models/User.js`

```javascript
import mongoose from "mongoose";

const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: true,
      trim: true
    },

    email: {
      type: String,
      required: true,
      unique: true,
      lowercase: true,
      trim: true
    },

    password: {
      type: String,
      required: true,
      minlength: 8,
      select: false
    },

    role: {
      type: String,
      enum: ["student", "teacher", "admin"],
      default: "student"
    }
  },
  {
    timestamps: true
  }
);

const User = mongoose.model("User", userSchema);

export default User;
```

### Step 6: Create `controllers/authController.js`

```javascript
import User from "../models/User.js";
import bcrypt from "bcrypt";
import jwt from "jsonwebtoken";

export const register = async (req, res) => {
  try {
    const { name, email, password } = req.body;

    if (!name || !email || !password) {
      return res.status(400).json({
        message: "All fields are required"
      });
    }

    if (typeof password !== "string" || password.length < 8) {
      return res.status(400).json({
        message: "Password must be at least 8 characters"
      });
    }

    const normalizedEmail = email.trim().toLowerCase();

    const existingUser = await User.findOne({
      email: normalizedEmail
    });

    if (existingUser) {
      return res.status(409).json({
        message: "Email already registered"
      });
    }

    const hashedPassword = await bcrypt.hash(password, 12);

    const user = await User.create({
      name,
      email: normalizedEmail,
      password: hashedPassword
    });

    res.status(201).json({
      message: "Registration successful",
      user: {
        id: user._id,
        name: user.name,
        email: user.email,
        role: user.role
      }
    });
  } catch (error) {
    if (error.code === 11000) {
      return res.status(409).json({
        message: "Email already registered"
      });
    }

    res.status(500).json({
      message: "Registration failed"
    });
  }
};

export const login = async (req, res) => {
  try {
    const { email, password } = req.body;

    if (!email || !password) {
      return res.status(400).json({
        message: "Email and password are required"
      });
    }

    const user = await User.findOne({
      email: email.trim().toLowerCase()
    }).select("+password");

    if (!user) {
      return res.status(401).json({
        message: "Invalid email or password"
      });
    }

    const isMatch = await bcrypt.compare(
      password,
      user.password
    );

    if (!isMatch) {
      return res.status(401).json({
        message: "Invalid email or password"
      });
    }

    const accessToken = jwt.sign(
      {
        userId: user._id,
        role: user.role
      },
      process.env.ACCESS_TOKEN_SECRET,
      {
        expiresIn: "15m",
        algorithm: "HS256"
      }
    );

    res.status(200).json({
      message: "Login successful",
      accessToken,
      user: {
        id: user._id,
        name: user.name,
        email: user.email,
        role: user.role
      }
    });
  } catch (error) {
    res.status(500).json({
      message: "Login failed"
    });
  }
};
```

### Step 7: Create `middleware/authMiddleware.js`

```javascript
import jwt from "jsonwebtoken";

export const authenticateUser = (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;

    if (!authHeader || !authHeader.startsWith("Bearer ")) {
      return res.status(401).json({
        message: "Authentication required"
      });
    }

    const token = authHeader.split(" ")[1];

    const decoded = jwt.verify(
      token,
      process.env.ACCESS_TOKEN_SECRET,
      {
        algorithms: ["HS256"]
      }
    );

    req.user = {
      userId: decoded.userId,
      role: decoded.role
    };

    next();
  } catch (error) {
    res.status(401).json({
      message: "Invalid or expired token"
    });
  }
};

export const authorizeRoles = (...roles) => {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({
        message: "Access denied"
      });
    }

    next();
  };
};
```

### Step 8: Create `routes/authRoutes.js`

```javascript
import express from "express";

import {
  register,
  login
} from "../controllers/authController.js";

import {
  authenticateUser,
  authorizeRoles
} from "../middleware/authMiddleware.js";

const router = express.Router();

router.post("/register", register);

router.post("/login", login);

router.get(
  "/profile",
  authenticateUser,
  (req, res) => {
    res.json({
      message: "Profile accessed successfully",
      user: req.user
    });
  }
);

router.get(
  "/admin",
  authenticateUser,
  authorizeRoles("admin"),
  (req, res) => {
    res.json({
      message: "Welcome Admin"
    });
  }
);

router.get(
  "/teacher",
  authenticateUser,
  authorizeRoles("teacher", "admin"),
  (req, res) => {
    res.json({
      message: "Welcome Teacher"
    });
  }
);

export default router;
```

### Step 9: Create `server.js`

```javascript
import express from "express";
import dotenv from "dotenv";

import connectDB from "./config/db.js";
import authRoutes from "./routes/authRoutes.js";

dotenv.config();

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.json({
    message: "Authentication API is running"
  });
});

app.use("/api/auth", authRoutes);

const startServer = async () => {
  await connectDB();

  app.listen(process.env.PORT || 5000, () => {
    console.log("Server running");
  });
};

startServer();
```

### Step 10: Create `.gitignore`

```text
node_modules/
.env
```

### Step 11: Run the Application

```bash
npm run dev
```

---

# 18. Testing Authentication APIs in Postman

### 1. Register User

```http
POST http://localhost:5000/api/auth/register
```

Request body:

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "password": "rahul12345"
}
```

Expected result:

```json
{
  "message": "Registration successful",
  "user": {
    "name": "Rahul",
    "email": "rahul@gmail.com",
    "role": "student"
  }
}
```

### 2. Login

```http
POST http://localhost:5000/api/auth/login
```

Request body:

```json
{
  "email": "rahul@gmail.com",
  "password": "rahul12345"
}
```

Expected response contains an access token.

### 3. Access Protected Profile

```http
GET http://localhost:5000/api/auth/profile
```

Add this request header:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

### 4. Access Admin Route

```http
GET http://localhost:5000/api/auth/admin
```

A student should receive:

```json
{
  "message": "Access denied"
}
```

Expected HTTP status: `403 Forbidden`.

### 5. Access Without Token

Send a request to:

```http
GET http://localhost:5000/api/auth/profile
```

Without an Authorization header, the API should return `401 Unauthorized`.

---

# 19. Production Security Checklist

A working login API is not automatically a secure authentication system.

Before deploying an authentication system, consider:

- [ ] Hash passwords using bcrypt or Argon2id.
- [ ] Never return password hashes.
- [ ] Validate and normalize user input.
- [ ] Add rate limiting to login and registration.
- [ ] Use generic login error messages.
- [ ] Use HTTPS.
- [ ] Store secrets in environment variables.
- [ ] Keep privileged roles out of public registration.
- [ ] Verify JWT signatures and expiration.
- [ ] Use short-lived access tokens.
- [ ] Implement refresh-token rotation and revocation.
- [ ] Store browser refresh tokens in secure HTTP-only cookies where appropriate.
- [ ] Protect cookie-based requests against CSRF.
- [ ] Protect the application against XSS.
- [ ] Implement password reset securely.
- [ ] Implement email verification.
- [ ] Invalidate sessions after password changes when appropriate.
- [ ] Use secure OAuth flows.
- [ ] Avoid logging passwords, tokens, and sensitive credentials.

---

# 20. Important Interview Questions

## Beginner Level

**1. What is authentication?**

Authentication is the process of verifying the identity of a user.

**2. What is authorization?**

Authorization determines what an authenticated user is allowed to access.

**3. What is password hashing?**

Password hashing converts a password into a one-way derived value that can be verified later without storing the original password.

**4. What is bcrypt?**

bcrypt is a password-hashing algorithm designed to make password guessing computationally expensive.

**5. What is JWT?**

JWT is a compact token format used to transfer signed claims between parties.

**6. What are the three parts of JWT?**

Header, payload, and signature.

**7. What is a protected route?**

A route that requires authentication before allowing access.

## Intermediate Level

**8. What is the difference between hashing and encryption?**

Hashing is designed to be one-way, while encryption is reversible with the correct key.

**9. What is an access token?**

A credential used to access protected resources.

**10. What is a refresh token?**

A credential used to obtain new access tokens after the current access token expires.

**11. What is an HTTP-only cookie?**

A cookie that cannot be directly accessed through browser JavaScript.

**12. What is a session?**

A server-managed mechanism for maintaining authenticated user state across requests.

**13. What is the difference between JWT and sessions?**

Traditional sessions store authentication state on the server, while stateless JWT authentication uses signed claims carried by the client.

**14. What is RBAC?**

Role-Based Access Control assigns permissions based on user roles.

**15. What is the difference between 401 and 403?**

401 means authentication is missing or invalid. 403 means the request is understood but access is not permitted.

## Advanced Level

**16. Why should access tokens have short expiration times?**

To reduce the time window during which a stolen token can be misused.

**17. Why do we need refresh tokens?**

To issue new access tokens without requiring the user to log in again.

**18. What is token rotation?**

Replacing a refresh token with a new one whenever it is used, while invalidating the previous token.

**19. Why is storing tokens in localStorage risky?**

JavaScript can access localStorage, so an XSS vulnerability may expose stored tokens.

**20. What is CSRF?**

Cross-Site Request Forgery tricks a browser into sending an unwanted authenticated request to a website.

**21. Does HTTP-only prevent XSS?**

No. It prevents JavaScript from directly reading the cookie, but it does not eliminate XSS vulnerabilities.

**22. Does HTTP-only prevent CSRF?**

No. Additional CSRF protections may be required because browsers automatically send matching cookies.

**23. What is OAuth?**

OAuth 2.0 is an authorization framework that enables applications to obtain limited access to resources.

**24. What is OpenID Connect?**

OpenID Connect is an identity layer built on OAuth 2.0 that enables user authentication.

**25. Why should passwords never be stored as plain text?**

Because a database leak would expose users' actual passwords.

---

# 21. Practical Assignments

## Beginner

- [ ] Create a User schema.
- [ ] Implement registration.
- [ ] Hash passwords using bcrypt.
- [ ] Implement login.
- [ ] Generate a JWT.
- [ ] Create authentication middleware.
- [ ] Create a protected profile API.
- [ ] Test authentication with Postman.

## Intermediate

- [ ] Add student, teacher, and admin roles.
- [ ] Implement RBAC middleware.
- [ ] Create admin-only routes.
- [ ] Implement HTTP-only cookies.
- [ ] Implement session-based authentication.
- [ ] Implement access and refresh tokens.
- [ ] Implement logout.
- [ ] Add login rate limiting.

## Advanced

- [ ] Implement refresh-token rotation.
- [ ] Store refresh-token hashes in MongoDB.
- [ ] Implement password reset using secure random tokens.
- [ ] Implement email verification.
- [ ] Add account/session revocation.
- [ ] Implement Google OAuth login.
- [ ] Implement GitHub OAuth login.
- [ ] Add CSRF protection for cookie-based authentication.
- [ ] Build a complete authentication system with frontend integration.

---

# 22. Quick Revision Cheat Sheet

| Concept | Important Syntax / Tool |
|---|---|
| Password hashing | `bcrypt.hash()` |
| Password comparison | `bcrypt.compare()` |
| Generate JWT | `jwt.sign()` |
| Verify JWT | `jwt.verify()` |
| JWT expiration | `expiresIn` |
| Set cookie | `res.cookie()` |
| Read cookie | `req.cookies` |
| Clear cookie | `res.clearCookie()` |
| Create session | `req.session` |
| Destroy session | `req.session.destroy()` |
| Authentication | `authenticateUser` |
| Authorization | `authorizeRoles()` |
| Random token | `crypto.randomBytes()` |
| Token hashing | `crypto.createHash()` |
| OAuth | Authorization Code Flow |
| Identity layer | OpenID Connect |

### Important Packages

```bash
npm install bcrypt
npm install jsonwebtoken
npm install cookie-parser
npm install express-session
npm install express-rate-limit
```

Additional packages for a complete implementation may include an email provider SDK, an OAuth client or Passport strategy, and a persistent session store.

---

# 23. Module 9 Completion Checklist

Before moving to Module 10, make sure you can:

- [ ] Explain authentication vs authorization.
- [ ] Explain password hashing.
- [ ] Hash passwords using bcrypt.
- [ ] Verify passwords using bcrypt.
- [ ] Explain JWT structure.
- [ ] Generate and verify JWTs.
- [ ] Understand access tokens.
- [ ] Understand refresh tokens.
- [ ] Explain cookies and HTTP-only cookies.
- [ ] Understand session-based authentication.
- [ ] Explain JWT vs sessions.
- [ ] Implement RBAC.
- [ ] Build protected routes.
- [ ] Implement registration and login.
- [ ] Understand password reset.
- [ ] Understand email verification.
- [ ] Explain OAuth and OpenID Connect.
- [ ] Understand common authentication vulnerabilities.

**Final Practical Goal:** Build a complete authentication backend using Express.js, MongoDB, Mongoose, bcrypt, and JWT, with registration, login, protected routes, role-based access, refresh-token management, password recovery, email verification, and social login.