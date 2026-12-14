# Module 3: Node.js Built-in Modules

## 1. File System Module (`fs`)

### Definition

The File System (`fs`) module is a built-in Node.js module that allows applications to interact with files and directories on the computer.

It provides functionality to:

- Create files.
- Read files.
- Write data into files.
- Append data to files.
- Delete files.
- Rename files.
- Create directories.
- Read directory contents.

### Importing the fs Module

CommonJS:

```javascript
const fs = require("node:fs");
```

ES Modules:

```javascript
import fs from "node:fs";
```

For Promise-based operations:

```javascript
const fs = require("node:fs/promises");
```

### 1.1 Synchronous vs Asynchronous File Operations

Node.js provides two major approaches to file operations.

**Synchronous Operations**

Synchronous operations block the executing JavaScript thread until the operation completes.

Example:

```javascript
const fs = require("node:fs");

console.log("Start");

const data = fs.readFileSync("hello.txt", "utf8");

console.log(data);

console.log("End");
```

Output:

```text
Start
Content of hello.txt
End
```

**Asynchronous Operations**

Asynchronous operations allow JavaScript to continue executing while the file operation is pending.

Example:

```javascript
const fs = require("node:fs");

console.log("Start");

fs.readFile("hello.txt", "utf8", (err, data) => {
    if (err) {
        console.error(err);
        return;
    }

    console.log(data);
});

console.log("End");
```

Output:

```text
Start
End
Content of hello.txt
```

The callback executes after the file-reading operation completes.

### 1.2 Reading a File

Using callback:

```javascript
const fs = require("node:fs");

fs.readFile("hello.txt", "utf8", (err, data) => {
    if (err) {
        console.error(err.message);
        return;
    }

    console.log(data);
});
```

Using synchronous method:

```javascript
const data = fs.readFileSync("hello.txt", "utf8");

console.log(data);
```

Using async/await:

```javascript
const fs = require("node:fs/promises");

async function readFile() {
    try {
        const data = await fs.readFile("hello.txt", "utf8");

        console.log(data);
    } catch (error) {
        console.error("Reading failed:", error.message);
    }
}

readFile();
```

### 1.3 Writing a File

`writeFile()` creates a file if it does not exist. If it already exists, its contents are replaced by default.

```javascript
const fs = require("node:fs/promises");

async function writeData() {
    try {
        await fs.writeFile("hello.txt", "Hello from Node.js");

        console.log("File written successfully");
    } catch (error) {
        console.error(error.message);
    }
}

writeData();
```

### 1.4 Appending Data

`appendFile()` adds data to the end of an existing file.

If the file does not exist, it creates the file.

```javascript
const fs = require("node:fs/promises");

async function appendData() {
    await fs.appendFile("hello.txt", "\nLearning Node.js");

    console.log("Data appended");
}

appendData();
```

### 1.5 Deleting a File

Use `unlink()` to delete a file.

```javascript
const fs = require("node:fs/promises");

async function deleteFile() {
    try {
        await fs.unlink("hello.txt");

        console.log("File deleted");
    } catch (error) {
        console.error(error.message);
    }
}

deleteFile();
```

### 1.6 Renaming a File

```javascript
const fs = require("node:fs/promises");

async function renameFile() {
    await fs.rename("hello.txt", "newfile.txt");

    console.log("File renamed");
}

renameFile();
```

### 1.7 Creating a Directory

```javascript
const fs = require("node:fs/promises");

async function createFolder() {
    await fs.mkdir("uploads", { recursive: true });

    console.log("Directory created");
}

createFolder();
```

The `recursive` option allows the creation of missing parent directories.

### 1.8 Reading Directory Contents

```javascript
const fs = require("node:fs/promises");

async function readDirectory() {
    const files = await fs.readdir(".");

    console.log(files);
}

readDirectory();
```

### 1.9 Checking Whether a File Exists

Use `access()` to check whether a file or directory can be accessed.

```javascript
const fs = require("node:fs/promises");

async function checkFile() {
    try {
        await fs.access("hello.txt");

        console.log("File exists");
    } catch {
        console.log("File does not exist or is inaccessible");
    }
}

checkFile();
```

Avoid relying on an existence check before opening a file for a critical operation. The file can change between the check and the actual operation. Prefer handling errors from the actual operation.

### 1.10 Getting File Information

`stat()` returns information about a file or directory.

```javascript
const fs = require("node:fs/promises");

async function fileInfo() {
    const stats = await fs.stat("hello.txt");

    console.log("File:", stats.isFile());
    console.log("Directory:", stats.isDirectory());
    console.log("Size:", stats.size);
    console.log("Created:", stats.birthtime);
    console.log("Modified:", stats.mtime);
}

fileInfo();
```

### Important fs Methods

| Method | Purpose |
|---|---|
| `readFile()` | Read a file asynchronously |
| `readFileSync()` | Read a file synchronously |
| `writeFile()` | Write or replace file contents |
| `appendFile()` | Append data |
| `unlink()` | Delete a file |
| `rename()` | Rename or move a file |
| `mkdir()` | Create a directory |
| `readdir()` | Read directory contents |
| `stat()` | Get file information |
| `access()` | Check file accessibility |
| `copyFile()` | Copy a file |
| `rm()` | Remove files or directories |

### Real-World Use Cases

- Uploading and storing files.
- Reading application configuration.
- Generating log files.
- Processing CSV files.
- Creating reports.
- Managing user documents.

**Interview Question: What is the difference between readFile() and readFileSync()?**

`readFile()` performs asynchronous file reading and allows the JavaScript thread to continue executing other work. `readFileSync()` blocks the executing thread until the operation finishes.

---

## 2. Path Module (`path`)

### Definition

The `path` module is a built-in Node.js module used to work with file and directory paths.

Different operating systems use different path separators:

- Windows: `\`
- Linux/macOS: `/`

The `path` module provides methods that help manage paths in a cross-platform manner.

### Importing

```javascript
const path = require("node:path");
```

### 2.1 path.join()

Combines multiple path segments into a single normalized path.

```javascript
const path = require("node:path");

const filePath = path.join("uploads", "images", "photo.jpg");

console.log(filePath);
```

Windows output:

```text
uploads\images\photo.jpg
```

### 2.2 path.resolve()

Creates an absolute path from the supplied path segments.

```javascript
const path = require("node:path");

const filePath = path.resolve("uploads", "photo.jpg");

console.log(filePath);
```

Example Windows output:

```text
C:\project\uploads\photo.jpg
```

The result depends on the current working directory.

### Difference Between join() and resolve()

| `path.join()` | `path.resolve()` |
|---|---|
| Combines path segments. | Resolves an absolute path. |
| Does not guarantee an absolute path. | Always returns an absolute path. |
| Normalizes separators and relative segments. | Resolves paths from right to left against the working directory or an absolute segment. |

### 2.3 path.basename()

Returns the last part of a path, usually the filename.

```javascript
const path = require("node:path");

const filePath = "/home/user/project/app.js";

console.log(path.basename(filePath));
```

Output:

```text
app.js
```

### 2.4 path.dirname()

Returns the directory portion of a path.

```javascript
const filePath = "/home/user/project/app.js";

console.log(path.dirname(filePath));
```

Output:

```text
/home/user/project
```

### 2.5 path.extname()

Returns the file extension.

```javascript
const filePath = "document.pdf";

console.log(path.extname(filePath));
```

Output:

```text
.pdf
```

### 2.6 path.parse()

Returns the components of a path as an object.

```javascript
const path = require("node:path");

const result = path.parse("/home/user/project/app.js");

console.log(result);
```

Output:

```javascript
{
    root: "/",
    dir: "/home/user/project",
    base: "app.js",
    ext: ".js",
    name: "app"
}
```

### 2.7 path.format()

Creates a path from an object containing path components.

```javascript
const path = require("node:path");

const filePath = path.format({
    dir: "/home/user/project",
    name: "app",
    ext: ".js"
});

console.log(filePath);
```

Output:

```text
/home/user/project/app.js
```

### 2.8 path.sep

Returns the platform-specific path separator.

```javascript
console.log(path.sep);
```

Output on Windows:

```text
\
```

### Real-World Example: Upload Directory

```javascript
const path = require("node:path");

const uploadPath = path.join(__dirname, "uploads", "profile.jpg");

console.log(uploadPath);
```

`__dirname` is available directly in CommonJS modules. In ES Modules, use an alternative based on `import.meta.url`.

### Important Interview Question

**What is the difference between path.join() and path.resolve()?**

`path.join()` combines path segments into a normalized path, whereas `path.resolve()` resolves the supplied segments into an absolute path.

---

## 3. HTTP Module (`http`)

### Definition

The `http` module is a built-in Node.js module used to create HTTP servers and communicate over the HTTP protocol.

It allows developers to build backend servers without using frameworks such as Express.js.

### Importing

```javascript
const http = require("node:http");
```

### 3.1 Creating a Basic HTTP Server

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    res.end("Hello from Node.js server");
});

server.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

Run:

```bash
node app.js
```

Open:

```text
http://localhost:3000
```

Response:

```text
Hello from Node.js server
```

### Understanding the Code

**http.createServer()**

Creates an HTTP server and registers a request listener.

**req (Request)**

Contains information about the incoming client request.

Examples:

- Request URL.
- HTTP method.
- Headers.
- Request body.

**res (Response)**

Used to send a response back to the client.

Examples:

- Response status code.
- Response headers.
- Response body.

**server.listen()**

Starts the server and makes it listen for incoming connections on the specified port.

### 3.2 Understanding HTTP Methods

HTTP methods describe the intended action of a request.

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create or submit data |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

### 3.3 Handling Different Routes

Node.js's built-in HTTP module does not provide Express-style routing automatically.

We can implement basic routing using `req.url` and `req.method`.

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    if (req.url === "/" && req.method === "GET") {
        res.writeHead(200, {
            "Content-Type": "text/plain"
        });

        res.end("Home Page");
    }

    else if (req.url === "/about" && req.method === "GET") {
        res.writeHead(200, {
            "Content-Type": "text/plain"
        });

        res.end("About Page");
    }

    else {
        res.writeHead(404, {
            "Content-Type": "text/plain"
        });

        res.end("Page Not Found");
    }
});

server.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

### 3.4 Sending JSON Responses

Backend APIs generally send JSON data.

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    const user = {
        id: 1,
        name: "Madhu",
        role: "Developer"
    };

    res.writeHead(200, {
        "Content-Type": "application/json"
    });

    res.end(JSON.stringify(user));
});

server.listen(3000);
```

Response:

```json
{
    "id": 1,
    "name": "Madhu",
    "role": "Developer"
}
```

### 3.5 Handling POST Request Body

The request body usually arrives in chunks. We collect those chunks and parse the JSON after receiving the complete body.

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    if (req.method === "POST" && req.url === "/users") {
        let body = "";

        req.on("data", chunk => {
            body += chunk;
        });

        req.on("end", () => {
            try {
                const user = JSON.parse(body);

                res.writeHead(201, {
                    "Content-Type": "application/json"
                });

                res.end(JSON.stringify({
                    message: "User created",
                    user
                }));
            } catch (error) {
                res.writeHead(400, {
                    "Content-Type": "application/json"
                });

                res.end(JSON.stringify({
                    error: "Invalid JSON"
                }));
            }
        });

        req.on("error", () => {
            if (!res.headersSent) {
                res.writeHead(400);
            }

            res.end();
        });
    } else {
        res.writeHead(404);
        res.end("Not Found");
    }
});

server.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

Test using Postman or curl:

```bash
curl -X POST http://localhost:3000/users -H "Content-Type: application/json" -d "{\"name\":\"Madhu\",\"age\":22}"
```

### 3.6 Important HTTP Concepts

**Status Codes**

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

**Headers**

Headers carry additional information about a request or response.

Example:

```javascript
res.writeHead(200, {
    "Content-Type": "application/json"
});
```

**Interview Question: What is the difference between req and res?**

`req` represents the incoming HTTP request from the client, whereas `res` is used by the server to send a response to that client.

---

## 4. HTTPS Module (`https`)

### Definition

The `https` module is a built-in Node.js module used to create secure HTTP servers and make HTTPS requests.

HTTPS stands for Hypertext Transfer Protocol Secure.

It uses TLS (Transport Layer Security) to protect communication between clients and servers.

### HTTP vs HTTPS

| HTTP | HTTPS |
|---|---|
| Communication is not encrypted by HTTP itself. | Communication is protected using TLS. |
| Commonly uses port 80. | Commonly uses port 443. |
| Data can be exposed during transmission without other protection. | TLS provides confidentiality and integrity. |
| No TLS certificate is required. | Server authentication generally uses a TLS certificate. |

### 4.1 Making an HTTPS Request

```javascript
const https = require("node:https");

https.get("https://jsonplaceholder.typicode.com/users/1", res => {
    let data = "";

    res.on("data", chunk => {
        data += chunk;
    });

    res.on("end", () => {
        try {
            console.log(JSON.parse(data));
        } catch (error) {
            console.error("Invalid response");
        }
    });
}).on("error", error => {
    console.error(error.message);
});
```

This makes a GET request to an HTTPS endpoint.

### 4.2 Creating an HTTPS Server

An HTTPS server requires a TLS private key and certificate.

Example file structure:

```text
project/
│
├── server.js
├── key.pem
└── cert.pem
```

Server:

```javascript
const https = require("node:https");
const fs = require("node:fs");

const options = {
    key: fs.readFileSync("key.pem"),
    cert: fs.readFileSync("cert.pem")
};

const server = https.createServer(options, (req, res) => {
    res.writeHead(200, {
        "Content-Type": "text/plain"
    });

    res.end("Secure HTTPS Server");
});

server.listen(4430, () => {
    console.log("HTTPS server running on port 4430");
});
```

For local development, a self-signed certificate can be generated using OpenSSL.

```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 365
```

A self-signed certificate is useful for testing but is not trusted by browsers by default.

### Important Points

- HTTPS uses TLS encryption.
- A server generally needs a certificate and private key.
- The private key must be kept secret.
- Production certificates should be issued by a trusted certificate authority or managed through a trusted infrastructure provider.

**Interview Question: Why do we need HTTPS?**

HTTPS protects communication through TLS, helping prevent attackers from reading or modifying data during transmission and allowing clients to authenticate the server.

---

## 5. Operating System Module (`os`)

### Definition

The `os` module provides information about the operating system on which the Node.js process is running.

It helps developers access system information such as:

- Operating system platform.
- CPU architecture.
- CPU information.
- Total memory.
- Free memory.
- Hostname.
- System uptime.
- User information.

### Importing

```javascript
const os = require("node:os");
```

### 5.1 os.platform()

Returns the operating system platform.

```javascript
console.log(os.platform());
```

Possible output:

```text
win32
```

Other common values:

- `linux`
- `darwin`

### 5.2 os.arch()

Returns CPU architecture.

```javascript
console.log(os.arch());
```

Example:

```text
x64
```

### 5.3 os.cpus()

Returns information about the available logical CPUs.

```javascript
console.log(os.cpus());
```

### 5.4 os.totalmem()

Returns total system memory in bytes.

```javascript
const totalMemory = os.totalmem();

console.log(totalMemory / 1024 / 1024 / 1024, "GB");
```

### 5.5 os.freemem()

Returns free system memory in bytes.

```javascript
console.log(os.freemem() / 1024 / 1024, "MB");
```

### 5.6 os.hostname()

Returns the computer's hostname.

```javascript
console.log(os.hostname());
```

### 5.7 os.uptime()

Returns the system uptime in seconds.

```javascript
console.log(os.uptime());
```

### 5.8 os.homedir()

Returns the current user's home directory.

```javascript
console.log(os.homedir());
```

### 5.9 os.tmpdir()

Returns the operating system's temporary directory.

```javascript
console.log(os.tmpdir());
```

### 5.10 Practical System Information Program

```javascript
const os = require("node:os");

console.log("Platform:", os.platform());

console.log("Architecture:", os.arch());

console.log("Hostname:", os.hostname());

console.log("Total Memory:", (os.totalmem() / 1024 ** 3).toFixed(2), "GB");

console.log("Free Memory:", (os.freemem() / 1024 ** 3).toFixed(2), "GB");

console.log("CPU Information:", os.cpus().length);

console.log("Home Directory:", os.homedir());

console.log("System Uptime:", os.uptime(), "seconds");
```

### Real-World Use Cases

- System monitoring tools.
- Resource monitoring.
- Server diagnostics.
- Cross-platform applications.
- Checking available system resources.

---

## 6. Events Module (`events`)

### Definition

The `events` module provides the EventEmitter class, which allows developers to create, register, and trigger custom events.

It is an important part of Node.js's event-driven programming model.

### Importing

```javascript
const EventEmitter = require("node:events");
```

### 6.1 Creating an EventEmitter

```javascript
const EventEmitter = require("node:events");

const emitter = new EventEmitter();
```

### 6.2 Registering an Event

Use `on()` to register an event listener.

```javascript
emitter.on("greet", () => {
    console.log("Hello from Node.js");
});
```

### 6.3 Triggering an Event

Use `emit()` to trigger an event.

```javascript
emitter.emit("greet");
```

Output:

```text
Hello from Node.js
```

### 6.4 Passing Data Through Events

```javascript
const EventEmitter = require("node:events");

const emitter = new EventEmitter();

emitter.on("userCreated", user => {
    console.log("New user:", user.name);
});

emitter.emit("userCreated", {
    id: 1,
    name: "Madhu"
});
```

Output:

```text
New user: Madhu
```

### 6.5 once()

`once()` registers a listener that executes only once.

```javascript
emitter.once("login", () => {
    console.log("User logged in");
});

emitter.emit("login");
emitter.emit("login");
```

Output:

```text
User logged in
```

### 6.6 off()

Removes a previously registered event listener.

```javascript
function greet() {
    console.log("Hello");
}

emitter.on("greet", greet);

emitter.off("greet", greet);

emitter.emit("greet");
```

There is no output because the listener was removed.

### 6.7 removeAllListeners()

Removes all listeners for a particular event, or all events if no event name is provided.

```javascript
emitter.removeAllListeners("greet");
```

### 6.8 Practical Example: Order Management

```javascript
const EventEmitter = require("node:events");

const orderEmitter = new EventEmitter();

orderEmitter.on("orderPlaced", order => {
    console.log("Order received:", order.id);
});

orderEmitter.on("orderPlaced", order => {
    console.log("Sending confirmation for:", order.customer);
});

orderEmitter.emit("orderPlaced", {
    id: 101,
    customer: "Madhu"
});
```

Output:

```text
Order received: 101
Sending confirmation for: Madhu
```

### Important EventEmitter Methods

| Method | Purpose |
|---|---|
| `on()` | Register an event listener |
| `emit()` | Trigger an event |
| `once()` | Register a one-time listener |
| `off()` | Remove a specific listener |
| `removeListener()` | Remove a specific listener |
| `removeAllListeners()` | Remove all listeners |
| `listenerCount()` | Count listeners for an event |

### Important: Error Events

An EventEmitter emitting an `'error'` event without a registered error listener can cause the process to throw an error and terminate.

Example:

```javascript
emitter.on("error", error => {
    console.error("Event error:", error.message);
});

emitter.emit("error", new Error("Something went wrong"));
```

### Real-World Use Cases

- Order processing.
- User registration notifications.
- Logging systems.
- Application events.
- Custom event-driven workflows.

---

## 7. Crypto Module (`crypto`)

### Definition

The `crypto` module provides cryptographic functionality in Node.js.

It supports:

- Hashing.
- Digital signatures.
- Encryption and decryption.
- Secure random number generation.
- Key derivation.

It is commonly used in security-sensitive backend applications.

### Importing

```javascript
const crypto = require("node:crypto");
```

### 7.1 Hashing

Hashing converts input data into a fixed-length output using a hash algorithm.

Hashing is generally a one-way operation. It is not intended to be reversed to recover the original input.

Example using SHA-256:

```javascript
const crypto = require("node:crypto");

const hash = crypto
    .createHash("sha256")
    .update("Hello Node.js")
    .digest("hex");

console.log(hash);
```

### How Does It Work?

1. `createHash()` creates a hash object.
2. `update()` provides the input data.
3. `digest()` generates the final hash.
4. `"hex"` converts the result into a hexadecimal string.

### 7.2 Secure Random Values

Use `randomBytes()` to generate cryptographically secure random bytes.

```javascript
const crypto = require("node:crypto");

const token = crypto.randomBytes(32).toString("hex");

console.log(token);
```

This generates a random 32-byte value represented as a 64-character hexadecimal string.

### 7.3 UUID Generation

```javascript
const crypto = require("node:crypto");

const id = crypto.randomUUID();

console.log(id);
```

Example output:

```text
550e8400-e29b-41d4-a716-446655440000
```

The exact UUID will differ each time.

### 7.4 HMAC

HMAC stands for Hash-based Message Authentication Code.

It combines a cryptographic hash function with a secret key to authenticate data integrity and authenticity.

```javascript
const crypto = require("node:crypto");

const hmac = crypto
    .createHmac("sha256", "my-secret-key")
    .update("Important message")
    .digest("hex");

console.log(hmac);
```

### 7.5 Password Hashing with scrypt

Passwords should not be stored as plain text or protected using a fast general-purpose hash such as SHA-256 alone.

Node.js provides `scrypt()` for password-based key derivation.

Example:

```javascript
const crypto = require("node:crypto");
const { promisify } = require("node:util");

const scrypt = promisify(crypto.scrypt);

async function hashPassword(password) {
    const salt = crypto.randomBytes(16).toString("hex");

    const derivedKey = await scrypt(password, salt, 64);

    return {
        salt,
        hash: derivedKey.toString("hex")
    };
}

async function verifyPassword(password, storedSalt, storedHash) {
    const derivedKey = await scrypt(password, storedSalt, 64);

    const originalHash = Buffer.from(storedHash, "hex");

    return (
        originalHash.length === derivedKey.length &&
        crypto.timingSafeEqual(originalHash, derivedKey)
    );
}

async function main() {
    const password = "MyStrongPassword123";

    const stored = await hashPassword(password);

    console.log("Stored:", stored);

    const isValid = await verifyPassword(
        password,
        stored.salt,
        stored.hash
    );

    console.log("Password valid:", isValid);
}

main();
```

In production, use appropriate scrypt parameters and resource limits, or a well-maintained password-hashing library such as Argon2 or bcrypt. Store the salt and hash, never the original password.

### 7.6 Encryption and Decryption

Encryption converts readable data into ciphertext using a key. Decryption converts ciphertext back into readable data using the correct key.

Example using AES-256-GCM:

```javascript
const crypto = require("node:crypto");

const algorithm = "aes-256-gcm";

const key = crypto.randomBytes(32);

function encrypt(text) {
    const iv = crypto.randomBytes(12);

    const cipher = crypto.createCipheriv(algorithm, key, iv);

    const encrypted = Buffer.concat([
        cipher.update(text, "utf8"),
        cipher.final()
    ]);

    const authTag = cipher.getAuthTag();

    return {
        iv: iv.toString("hex"),
        encrypted: encrypted.toString("hex"),
        authTag: authTag.toString("hex")
    };
}

function decrypt(data) {
    const decipher = crypto.createDecipheriv(
        algorithm,
        key,
        Buffer.from(data.iv, "hex")
    );

    decipher.setAuthTag(Buffer.from(data.authTag, "hex"));

    const decrypted = Buffer.concat([
        decipher.update(Buffer.from(data.encrypted, "hex")),
        decipher.final()
    ]);

    return decrypted.toString("utf8");
}

const encryptedData = encrypt("Hello Node.js");

console.log("Encrypted:", encryptedData);

console.log("Decrypted:", decrypt(encryptedData));
```

For production applications, keys must be securely managed and persisted outside the source code. Never generate a new encryption key on every restart if you need to decrypt previously stored data.

### Important Crypto Concepts

| Concept | Purpose |
|---|---|
| Hashing | One-way transformation of data |
| Encryption | Protects data using a key |
| Decryption | Recovers encrypted data |
| HMAC | Authenticates data using a secret key |
| Salt | Random value used in password hashing |
| IV/Nonce | Value used by encryption algorithms |
| UUID | Unique identifier generation |

### Interview Question

**What is the difference between hashing and encryption?**

Hashing is generally a one-way transformation used for verification and integrity. Encryption is reversible when the correct key and required parameters are available.

---

## 8. URL Module (`url`)

### Definition

The `url` module provides functionality to parse, construct, and manipulate URLs.

URL stands for Uniform Resource Locator.

Example:

```text
https://example.com:8080/products?id=101&category=electronics
```

### Importing

```javascript
const { URL } = require("node:url");
```

### 8.1 Creating a URL Object

```javascript
const myURL = new URL(
    "https://example.com:8080/products?id=101&category=electronics"
);

console.log(myURL);
```

### 8.2 Accessing URL Properties

```javascript
const myURL = new URL("https://example.com/products?id=101");

console.log(myURL.protocol);
console.log(myURL.hostname);
console.log(myURL.port);
console.log(myURL.pathname);
console.log(myURL.search);
console.log(myURL.hash);
```

Output:

```text
https:
example.com

/products
?id=101
```

The port and hash are empty because they were not specified.

### Important URL Properties

| Property | Description |
|---|---|
| `protocol` | Protocol such as https: |
| `hostname` | Domain name |
| `host` | Hostname and port |
| `port` | Port number |
| `pathname` | URL path |
| `search` | Query string |
| `hash` | Fragment identifier |
| `origin` | Scheme, host, and port |

### 8.3 URLSearchParams

Used to access and manipulate query parameters.

```javascript
const myURL = new URL("https://example.com/products?id=101");

console.log(myURL.searchParams.get("id"));
```

Output:

```text
101
```

### Adding Query Parameters

```javascript
const myURL = new URL("https://example.com/products");

myURL.searchParams.set("category", "electronics");

myURL.searchParams.set("price", "500");

console.log(myURL.href);
```

Output:

```text
https://example.com/products?category=electronics&price=500
```

### 8.4 Removing Query Parameters

```javascript
myURL.searchParams.delete("price");
```

### 8.5 Iterating Over Query Parameters

```javascript
const myURL = new URL("https://example.com/products?id=101&category=electronics");

for (const [key, value] of myURL.searchParams) {
    console.log(key, value);
}
```

### 8.6 Practical Use in HTTP Server

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    const url = new URL(req.url, "http://localhost:3000");

    const search = url.searchParams.get("search");

    res.writeHead(200, {
        "Content-Type": "application/json"
    });

    res.end(JSON.stringify({
        search
    }));
});

server.listen(3000);
```

Visit:

```text
http://localhost:3000/products?search=laptop
```

Response:

```json
{
    "search": "laptop"
}
```

**Interview Question: What is the difference between pathname and search?**

`pathname` represents the path portion of the URL, whereas `search` represents the query string, including the leading question mark.

---

## 9. Stream Module (`stream`)

### Definition

A stream is an abstraction for handling data piece by piece instead of loading the entire data into memory at once.

Streams are particularly useful when working with large files, network communication, and real-time data processing.

### Why Do We Need Streams?

Suppose a file is 2 GB in size.

If we use `readFile()`, Node.js attempts to read the entire file into memory.

This can consume significant memory.

With streams, Node.js processes the file in smaller chunks.

### Types of Streams

Node.js provides four major types of streams.

**1. Readable Stream**

Used to read data.

Examples:
- Reading a file.
- Receiving HTTP request data.

**2. Writable Stream**

Used to write data.

Examples:
- Writing a file.
- Sending HTTP response data.

**3. Duplex Stream**

Supports both reading and writing.

Example:
- TCP sockets.

**4. Transform Stream**

A type of Duplex stream that transforms data while passing it through.

Examples:
- Compression.
- Decompression.
- Data conversion.

### 9.1 Reading a File Using Streams

```javascript
const fs = require("node:fs");

const readable = fs.createReadStream("large.txt", {
    encoding: "utf8"
});

readable.on("data", chunk => {
    console.log("Received chunk:", chunk.length);
});

readable.on("end", () => {
    console.log("File reading completed");
});

readable.on("error", error => {
    console.error(error.message);
});
```

The `data` event fires when a chunk is available.

The `end` event fires when there is no more data to read.

### 9.2 Writing a File Using Streams

```javascript
const fs = require("node:fs");

const writable = fs.createWriteStream("output.txt");

writable.write("Hello from Node.js\n");

writable.write("Learning streams\n");

writable.end("Writing completed");

writable.on("finish", () => {
    console.log("File written successfully");
});

writable.on("error", error => {
    console.error(error.message);
});
```

### 9.3 Piping Streams

`pipe()` connects a readable stream to a writable stream.

Example:

```javascript
const fs = require("node:fs");

const readable = fs.createReadStream("input.txt");

const writable = fs.createWriteStream("output.txt");

readable.pipe(writable);
```

Data flows directly from the source to the destination.

### 9.4 Stream Pipeline

`pipeline()` is generally preferred for connecting streams because it handles errors and stream cleanup more effectively.

```javascript
const fs = require("node:fs");
const { pipeline } = require("node:stream/promises");

async function copyFile() {
    try {
        await pipeline(
            fs.createReadStream("input.txt"),
            fs.createWriteStream("output.txt")
        );

        console.log("File copied successfully");
    } catch (error) {
        console.error(error.message);
    }
}

copyFile();
```

### 9.5 Backpressure

Backpressure occurs when data is produced faster than the destination can consume it.

Without proper flow control, memory usage can increase significantly.

Streams help manage backpressure automatically when used correctly.

For example, `pipe()` and `pipeline()` coordinate data flow between streams.

### Stream vs Buffer

| Stream | Buffer |
|---|---|
| Processes data in chunks. | Represents binary data in memory. |
| Useful for large data. | Useful for holding and manipulating byte sequences. |
| Supports continuous data processing. | Stores a finite sequence of bytes. |
| Can reduce memory consumption. | Requires memory for its stored data. |

### Real-World Use Cases

- Video streaming.
- Large file uploads.
- File downloads.
- Data compression.
- Processing logs.
- Network communication.

### Interview Question

**What is backpressure in Node.js?**

Backpressure occurs when a writable stream cannot consume data as quickly as a readable stream produces it. It is a flow-control mechanism that prevents excessive buffering and memory consumption.

---

## 10. Buffer Module (`buffer`)

### Definition

A Buffer is a Node.js object used to represent and manipulate raw binary data.

JavaScript strings represent text, but many operations involve binary data such as:

- Images.
- Videos.
- PDFs.
- Audio.
- Network packets.
- File contents.

The Buffer API allows Node.js to work with such data.

### Importing

```javascript
const { Buffer } = require("node:buffer");
```

The `Buffer` class is also available globally in Node.js.

### 10.1 Creating a Buffer

```javascript
const buffer = Buffer.from("Hello Node.js");

console.log(buffer);
```

Output:

```text
<Buffer 48 65 6c 6c 6f 20 4e 6f 64 65 2e 6a 73>
```

These hexadecimal values represent the bytes of the text encoded using UTF-8.

### 10.2 Converting Buffer to String

```javascript
const buffer = Buffer.from("Hello Node.js");

console.log(buffer.toString());
```

Output:

```text
Hello Node.js
```

### 10.3 Creating Buffer with a Specific Size

```javascript
const buffer = Buffer.alloc(10);

console.log(buffer);
```

Output:

```text
<Buffer 00 00 00 00 00 00 00 00 00 00>
```

`Buffer.alloc()` creates a zero-filled buffer of the requested size.

### 10.4 Buffer Length

```javascript
const buffer = Buffer.from("Hello");

console.log(buffer.length);
```

Output:

```text
5
```

Buffer length is measured in bytes, not necessarily the number of characters.

For example:

```javascript
const buffer = Buffer.from("😊");

console.log(buffer.length);
```

Output:

```text
4
```

The emoji occupies four bytes in UTF-8.

### 10.5 Writing to a Buffer

```javascript
const buffer = Buffer.alloc(20);

buffer.write("Node.js");

console.log(buffer.toString());
```

### 10.6 Comparing Buffers

```javascript
const first = Buffer.from("Hello");

const second = Buffer.from("Hello");

console.log(first.equals(second));
```

Output:

```text
true
```

### 10.7 Combining Buffers

```javascript
const first = Buffer.from("Hello ");

const second = Buffer.from("Node.js");

const result = Buffer.concat([first, second]);

console.log(result.toString());
```

Output:

```text
Hello Node.js
```

### Important Buffer Methods

| Method | Purpose |
|---|---|
| `Buffer.from()` | Create a buffer from data |
| `Buffer.alloc()` | Create a zero-filled buffer |
| `Buffer.allocUnsafe()` | Allocate an uninitialized buffer |
| `Buffer.concat()` | Combine buffers |
| `Buffer.isBuffer()` | Check whether a value is a buffer |
| `buffer.toString()` | Convert buffer into a string |
| `buffer.equals()` | Compare buffers |
| `buffer.length` | Get buffer size in bytes |

**Security Note:** `Buffer.allocUnsafe()` may contain old memory data until overwritten. Never expose its contents before initializing them.

### Interview Question

**Why does Node.js use Buffer?**

Buffer allows Node.js to process raw binary data efficiently, especially when handling files, network communication, streams, and media.

---

## 11. Utility Module (`util`)

### Definition

The `util` module provides utility functions that help developers work with different Node.js features.

It includes functionality for:

- Promisifying callback-based functions.
- Inspecting objects.
- Formatting strings.
- Debugging.
- Type checking and other utilities.

### Importing

```javascript
const util = require("node:util");
```

### 11.1 util.promisify()

Converts a callback-based function that follows the Node.js error-first callback convention into a function returning a Promise.

Example:

```javascript
const fs = require("node:fs");
const util = require("node:util");

const readFileAsync = util.promisify(fs.readFile);

async function readData() {
    try {
        const data = await readFileAsync("hello.txt", "utf8");

        console.log(data);
    } catch (error) {
        console.error(error.message);
    }
}

readData();
```

This allows us to use `await` with callback-based APIs.

### 11.2 util.callbackify()

Converts an async function or Promise-returning function into a callback-style function.

```javascript
const util = require("node:util");

async function getData() {
    return "Data received";
}

const callbackFunction = util.callbackify(getData);

callbackFunction((err, result) => {
    if (err) {
        console.error(err);
        return;
    }

    console.log(result);
});
```

Output:

```text
Data received
```

### 11.3 util.inspect()

Converts an object into a readable string representation.

```javascript
const util = require("node:util");

const user = {
    name: "Madhu",
    skills: ["JavaScript", "Node.js"]
};

console.log(util.inspect(user, {
    colors: true,
    depth: null
}));
```

Useful for debugging complex objects.

### 11.4 util.format()

Formats strings using placeholders.

```javascript
const util = require("node:util");

const message = util.format(
    "Name: %s, Age: %d",
    "Madhu",
    22
);

console.log(message);
```

Output:

```text
Name: Madhu, Age: 22
```

### Important Methods

| Method | Purpose |
|---|---|
| `promisify()` | Convert callback API to Promise API |
| `callbackify()` | Convert Promise API to callback style |
| `inspect()` | Inspect objects |
| `format()` | Format strings |

---

## 12. Process Module (`process`)

### Definition

The `process` object is a global object in Node.js that provides information about and control over the current Node.js process.

A process represents a running instance of a program.

You do not need to import the process object.

### 12.1 process.version

Returns the Node.js version.

```javascript
console.log(process.version);
```

Example:

```text
v22.x.x
```

### 12.2 process.platform

Returns the operating system platform.

```javascript
console.log(process.platform);
```

Example:

```text
win32
```

### 12.3 process.arch

Returns the CPU architecture.

```javascript
console.log(process.arch);
```

Example:

```text
x64
```

### 12.4 process.argv

Returns command-line arguments.

Example:

```javascript
console.log(process.argv);
```

Run:

```bash
node app.js Madhu 22
```

The array contains:

```text
process.argv[0] -> Node.js executable path
process.argv[1] -> JavaScript file path
process.argv[2] -> Madhu
process.argv[3] -> 22
```

Practical example:

```javascript
const name = process.argv[2];

const age = process.argv[3];

console.log(`Name: ${name}`);

console.log(`Age: ${age}`);
```

### 12.5 process.env

Provides access to environment variables.

Example:

```javascript
console.log(process.env.NODE_ENV);
```

Environment variables are commonly used for:

- Database connection strings.
- API keys.
- JWT secrets.
- Application configuration.
- Deployment environments.

Set an environment variable in PowerShell:

```powershell
$env:NODE_ENV="development"
node app.js
```

### 12.6 process.cwd()

Returns the current working directory.

```javascript
console.log(process.cwd());
```

### 12.7 process.pid

Returns the current process ID.

```javascript
console.log(process.pid);
```

### 12.8 process.memoryUsage()

Returns memory usage information.

```javascript
console.log(process.memoryUsage());
```

Important properties include:

- `rss`: Total resident memory used by the process.
- `heapTotal`: Total allocated V8 heap memory.
- `heapUsed`: V8 heap memory currently used.
- `external`: Memory used by C++ objects associated with JavaScript objects.
- `arrayBuffers`: Memory allocated for ArrayBuffers and Buffers.

### 12.9 process.exit()

Terminates the Node.js process.

```javascript
process.exit(0);
```

Common exit codes:

| Code | Meaning |
|---|---|
| 0 | Successful execution |
| Non-zero | Error or unsuccessful execution |

Avoid using `process.exit()` unnecessarily because it can terminate the process before pending asynchronous operations complete.

### 12.10 process.on()

Used to register process-level event listeners.

```javascript
process.on("uncaughtException", error => {
    console.error("Uncaught exception:", error.message);

    process.exit(1);
});
```

This is useful for last-resort logging, but an application should not normally continue operating after an uncaught exception. Perform appropriate cleanup and restart through a process manager.

### 12.11 Practical Process Information Program

```javascript
console.log("Node Version:", process.version);

console.log("Platform:", process.platform);

console.log("Architecture:", process.arch);

console.log("Process ID:", process.pid);

console.log("Current Directory:", process.cwd());

console.log("Environment:", process.env.NODE_ENV);

console.log("Memory Usage:", process.memoryUsage());
```

### Interview Question

**What is the difference between process.cwd() and __dirname?**

`process.cwd()` returns the current working directory from which the process was started or changed to.

`__dirname` returns the directory path of the current CommonJS module.

They can be different.

In ES Modules, `__dirname` is not available by default.

---

## 13. Child Process Module (`child_process`)

### Definition

The `child_process` module allows a Node.js application to create and manage external processes.

A child process is a separate operating-system process started by another process.

It can be used to:

- Execute terminal commands.
- Run Python scripts.
- Execute system utilities.
- Perform independent tasks.
- Run other programs.

### Importing

```javascript
const { exec, spawn, fork } = require("node:child_process");
```

### Types of Child Process Methods

1. `exec()`
2. `execFile()`
3. `spawn()`
4. `fork()`

### 13.1 exec()

Executes a command in a shell and collects its output.

Example:

```javascript
const { exec } = require("node:child_process");

exec("node -v", (error, stdout, stderr) => {
    if (error) {
        console.error(error.message);
        return;
    }

    if (stderr) {
        console.error(stderr);
    }

    console.log(stdout);
});
```

Output:

```text
v22.x.x
```

The exact version depends on your installation.

**Important:** `exec()` buffers the command output, so it is suitable for relatively small outputs.

### 13.2 execFile()

Executes a specified executable directly without creating a shell by default.

Example:

```javascript
const { execFile } = require("node:child_process");

execFile(
    process.execPath,
    ["-v"],
    (error, stdout, stderr) => {
        if (error) {
            console.error(error.message);
            return;
        }

        console.log(stdout);
    }
);
```

Here, `process.execPath` refers to the current Node.js executable.

### 13.3 spawn()

Starts a process and provides its input/output as streams.

It is useful for commands that produce large or continuous output.

Example:

```javascript
const { spawn } = require("node:child_process");

const child = spawn("node", ["-v"]);

child.stdout.on("data", data => {
    console.log("Output:", data.toString());
});

child.stderr.on("data", data => {
    console.error(data.toString());
});

child.on("close", code => {
    console.log("Process exited with code:", code);
});
```

### 13.4 fork()

Creates a new Node.js process and provides a built-in communication channel between the parent and child processes.

Create `child.js`:

```javascript
process.on("message", message => {
    console.log("Child received:", message);

    process.send({
        message: "Hello from child process"
    });
});
```

Create `app.js`:

```javascript
const { fork } = require("node:child_process");

const child = fork("./child.js");

child.send("Hello from parent");

child.on("message", message => {
    console.log("Parent received:", message);
});

child.on("close", code => {
    console.log("Child exited:", code);
});
```

### Comparison

| Method | Purpose |
|---|---|
| `exec()` | Execute shell commands and buffer output |
| `execFile()` | Execute a specific executable directly |
| `spawn()` | Execute commands using streaming input/output |
| `fork()` | Create another Node.js process with IPC communication |

### Important Security Warning

Never directly pass untrusted user input into shell commands.

Dangerous example:

```javascript
exec(`some-command ${userInput}`);
```

This can create command injection vulnerabilities.

Prefer `execFile()` or `spawn()` with a fixed executable and separately supplied arguments. Validate user input and avoid enabling shell execution unless absolutely necessary.

### Child Process vs Worker Threads

| Child Process | Worker Threads |
|---|---|
| Creates a separate OS process. | Creates a separate JavaScript execution thread. |
| Has separate memory space by default. | Can share memory using SharedArrayBuffer. |
| Communicates using IPC. | Communicates using messages and shared memory. |
| Useful for running external programs. | Useful for CPU-intensive JavaScript tasks. |

---

## 14. Zlib Module (`zlib`)

### Definition

The `zlib` module provides compression and decompression functionality in Node.js.

Compression reduces the size of data, which can improve storage efficiency and network transfer performance.

Node.js supports compression algorithms such as:

- Gzip.
- Deflate.
- Brotli.

### Importing

```javascript
const zlib = require("node:zlib");
```

### 14.1 Gzip Compression

Gzip compresses data into a smaller representation.

Example:

```javascript
const zlib = require("node:zlib");

const input = "Hello Node.js ".repeat(100);

zlib.gzip(input, (error, compressed) => {
    if (error) {
        console.error(error);
        return;
    }

    console.log("Original size:", Buffer.byteLength(input));

    console.log("Compressed size:", compressed.length);
});
```

The compressed output is a Buffer.

### 14.2 Gzip Decompression

```javascript
const zlib = require("node:zlib");

const input = Buffer.from("Hello Node.js ".repeat(100));

zlib.gzip(input, (error, compressed) => {
    if (error) {
        console.error(error);
        return;
    }

    zlib.gunzip(compressed, (error, decompressed) => {
        if (error) {
            console.error(error);
            return;
        }

        console.log(decompressed.toString());
    });
});
```

### 14.3 File Compression Using Streams

This example compresses a file without loading the entire file into memory.

```javascript
const fs = require("node:fs");
const zlib = require("node:zlib");
const { pipeline } = require("node:stream/promises");

async function compressFile() {
    try {
        await pipeline(
            fs.createReadStream("input.txt"),
            zlib.createGzip(),
            fs.createWriteStream("input.txt.gz")
        );

        console.log("File compressed successfully");
    } catch (error) {
        console.error(error.message);
    }
}

compressFile();
```

### 14.4 Decompressing a File

```javascript
const fs = require("node:fs");
const zlib = require("node:zlib");
const { pipeline } = require("node:stream/promises");

async function decompressFile() {
    try {
        await pipeline(
            fs.createReadStream("input.txt.gz"),
            zlib.createGunzip(),
            fs.createWriteStream("output.txt")
        );

        console.log("File decompressed successfully");
    } catch (error) {
        console.error(error.message);
    }
}

decompressFile();
```

### Important Methods

| Method | Purpose |
|---|---|
| `gzip()` | Compress using Gzip |
| `gunzip()` | Decompress Gzip data |
| `deflate()` | Compress using Deflate |
| `inflate()` | Decompress Deflate data |
| `createGzip()` | Create a Gzip transform stream |
| `createGunzip()` | Create a Gzip decompression stream |
| `brotliCompress()` | Compress using Brotli |
| `brotliDecompress()` | Decompress Brotli data |

### Real-World Use Cases

- Compressing files.
- Reducing API response sizes.
- Optimizing network transfers.
- Storing compressed backups.
- Processing large data streams.

### Interview Question

**What is the difference between compression and encryption?**

Compression reduces the size of data, whereas encryption protects data confidentiality. Compression does not provide security.

---

# 15. Practical Project: Node.js File Management Server

Now combine the built-in modules to build a small backend application without Express.js.

### Project Objective

Create a simple HTTP server that:

1. Accepts user information.
2. Stores user information in a JSON file.
3. Reads all users.
4. Returns user data through an API.
5. Uses built-in Node.js modules.

### Project Structure

```text
node-file-server/
│
├── app.js
├── users.json
└── package.json
```

### Step 1: Initialize Project

```bash
mkdir node-file-server
cd node-file-server
npm init -y
```

### Step 2: Create users.json

```json
[]
```

### Step 3: Create app.js

```javascript
const http = require("node:http");
const fs = require("node:fs/promises");
const path = require("node:path");

const PORT = 3000;

const filePath = path.join(__dirname, "users.json");

async function readUsers() {
    try {
        const data = await fs.readFile(filePath, "utf8");

        return JSON.parse(data);
    } catch (error) {
        if (error.code === "ENOENT") {
            return [];
        }

        throw error;
    }
}

async function saveUsers(users) {
    await fs.writeFile(
        filePath,
        JSON.stringify(users, null, 2)
    );
}

const server = http.createServer(async (req, res) => {
    try {
        if (req.method === "GET" && req.url === "/users") {
            const users = await readUsers();

            res.writeHead(200, {
                "Content-Type": "application/json"
            });

            res.end(JSON.stringify(users));
        }

        else if (req.method === "POST" && req.url === "/users") {
            let body = "";

            req.on("data", chunk => {
                body += chunk;
            });

            req.on("end", async () => {
                try {
                    const user = JSON.parse(body);

                    if (
                        typeof user.name !== "string" ||
                        !user.name.trim() ||
                        typeof user.email !== "string" ||
                        !user.email.trim()
                    ) {
                        res.writeHead(400, {
                            "Content-Type": "application/json"
                        });

                        res.end(JSON.stringify({
                            error: "Name and email are required"
                        }));

                        return;
                    }

                    const users = await readUsers();

                    const newUser = {
                        id: Date.now(),
                        name: user.name,
                        email: user.email
                    };

                    users.push(newUser);

                    await saveUsers(users);

                    res.writeHead(201, {
                        "Content-Type": "application/json"
                    });

                    res.end(JSON.stringify({
                        message: "User created successfully",
                        user: newUser
                    }));
                } catch (error) {
                    res.writeHead(400, {
                        "Content-Type": "application/json"
                    });

                    res.end(JSON.stringify({
                        error: "Invalid request data"
                    }));
                }
            });

            req.on("error", error => {
                console.error(error);
            });
        }

        else {
            res.writeHead(404, {
                "Content-Type": "application/json"
            });

            res.end(JSON.stringify({
                error: "Route not found"
            }));
        }
    } catch (error) {
        console.error(error);

        if (!res.headersSent) {
            res.writeHead(500, {
                "Content-Type": "application/json"
            });
        }

        res.end(JSON.stringify({
            error: "Internal server error"
        }));
    }
});

server.listen(PORT, () => {
    console.log(`Server running at http://localhost:${PORT}`);
});
```

### Step 4: Run the Server

```bash
node app.js
```

### Step 5: Test GET API

```bash
curl http://localhost:3000/users
```

### Step 6: Test POST API

```bash
curl -X POST http://localhost:3000/users -H "Content-Type: application/json" -d "{\"name\":\"Madhu\",\"email\":\"madhu@example.com\"}"
```

### Step 7: Check users.json

After successfully creating a user:

```json
[
    {
        "id": 1760000000000,
        "name": "Madhu",
        "email": "madhu@example.com"
    }
]
```

The ID shown above is illustrative; the actual value is generated at runtime.

### Concepts Used

| Module | Usage |
|---|---|
| `http` | Creating the backend server |
| `fs` | Reading and writing user data |
| `path` | Creating the JSON file path |
| `process` | Runtime execution |
| `JSON` | Parsing and storing user data |

**Important limitation:** This project is for learning. A production application should use a database, request-size limits, robust validation, authentication, authorization, and safe concurrent file handling rather than treating a JSON file as a database.

---

# 16. Important Interview Questions

### Q1. What are built-in modules in Node.js?

Built-in modules are modules provided by Node.js itself. They provide functionality such as file handling, networking, cryptography, operating-system information, and process management without requiring external npm packages.

### Q2. What is the difference between fs and path?

`fs` is used for interacting with files and directories, whereas `path` is used for constructing and manipulating file paths.

### Q3. What is the difference between readFile() and readFileSync()?

`readFile()` is asynchronous and does not block the JavaScript thread while waiting for the operation. `readFileSync()` blocks the executing thread until the operation completes.

### Q4. What is the difference between writeFile() and appendFile()?

`writeFile()` replaces the existing contents by default, whereas `appendFile()` adds data to the end of the file.

### Q5. What is an HTTP server?

An HTTP server receives HTTP requests from clients, processes them, and sends HTTP responses.

### Q6. What is the difference between HTTP and HTTPS?

HTTP is an application protocol, while HTTPS is HTTP communication protected by TLS encryption and authentication.

### Q7. What is EventEmitter?

EventEmitter is a class from Node.js's events module that allows applications to register listeners and trigger custom events.

### Q8. What is the difference between on() and once()?

`on()` registers a listener that can execute multiple times, whereas `once()` registers a listener that is automatically removed after its first execution.

### Q9. What is the crypto module?

The crypto module provides cryptographic features such as hashing, encryption, decryption, HMAC, and secure random value generation.

### Q10. What is the difference between hashing and encryption?

Hashing is generally one-way, while encryption is reversible using the appropriate key.

### Q11. What is a stream in Node.js?

A stream is an abstraction for processing data incrementally in chunks instead of loading all the data into memory at once.

### Q12. What are the four types of streams?

Readable, Writable, Duplex, and Transform.

### Q13. What is backpressure?

Backpressure is a flow-control mechanism that prevents a faster data producer from overwhelming a slower consumer.

### Q14. What is a Buffer?

A Buffer represents raw binary data in Node.js and is useful for handling files, network packets, images, and other binary information.

### Q15. What is process.env?

`process.env` provides access to environment variables available to the running Node.js process.

### Q16. What is process.argv?

`process.argv` is an array containing the command-line arguments passed when starting a Node.js application.

### Q17. What is process.cwd()?

It returns the current working directory of the Node.js process.

### Q18. What is the child_process module?

It allows Node.js applications to create and manage separate operating-system processes and execute external programs.

### Q19. What is the difference between spawn() and exec()?

`exec()` runs a command in a shell and buffers its output, whereas `spawn()` provides streaming input and output and is useful for larger or continuous output.

### Q20. What is the zlib module?

The zlib module provides compression and decompression functionality using algorithms such as Gzip, Deflate, and Brotli.

### Q21. What is util.promisify()?

It converts a callback-based function that follows the Node.js error-first callback convention into a Promise-returning function.

### Q22. What is the difference between path.join() and path.resolve()?

`path.join()` combines and normalizes path segments, whereas `path.resolve()` generates an absolute path.

### Q23. What is the difference between Buffer and Stream?

Buffer represents binary data stored in memory, whereas streams allow data to be processed incrementally in chunks.

### Q24. Does every asynchronous Node.js operation use the libuv thread pool?

No. Some operations use the thread pool, while network I/O is generally handled through operating-system asynchronous I/O mechanisms.

