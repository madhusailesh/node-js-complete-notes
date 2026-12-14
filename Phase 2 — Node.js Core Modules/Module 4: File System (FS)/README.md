# Module 4: File System (FS) in Node.js

## 1. Introduction to the File System Module

The **File System (`fs`) module** is a built-in Node.js module that allows applications to interact with files and directories on a computer.

Using the `fs` module, we can:

- Read data from files.
- Create new files.
- Write and update file contents.
- Append data to existing files.
- Delete files.
- Rename files.
- Create and remove directories.
- Read directory contents.
- Handle file uploads on a server.

You do not need to install an external package because `fs` is included with Node.js.

### Importing the FS Module

Node.js supports two module systems.

**ES Modules:**

```js
import fs from "node:fs";
```

For promise-based methods:

```js
import fs from "node:fs/promises";
```

**CommonJS:**

```js
const fs = require("node:fs");
```

For promise-based methods:

```js
const fs = require("node:fs/promises");
```

> In modern Node.js projects, prefer the `node:` prefix when importing built-in modules.

---

## 2. Understanding the Three FS APIs

Node.js provides three common ways to perform file operations.

| API | Working style | Example |
|---|---|---|
| Callback-based | Uses callbacks | `fs.readFile()` |
| Promise-based | Uses Promises and async/await | `fs.promises.readFile()` |
| Synchronous | Blocks execution | `fs.readFileSync()` |

### A. Callback-Based FS

Callback-based methods execute an operation and call a callback function when the operation finishes.

Example:

```js
import fs from "node:fs";

fs.readFile("hello.txt", "utf-8", (err, data) => {
  if (err) {
    console.error(err);
    return;
  }

  console.log(data);
});

console.log("This runs before the file is read");
```

**Explanation:**

- `readFile()` starts reading the file.
- Node.js continues executing other code.
- Once the operation finishes, the callback executes.
- If an error occurs, it is passed through `err`.

This is a non-blocking operation.

### B. Promise-Based FS

Promise-based methods return a Promise that can be handled using `.then()` or `async/await`.

Example:

```js
import fs from "node:fs/promises";

async function readData() {
  try {
    const data = await fs.readFile("hello.txt", "utf-8");
    console.log(data);
  } catch (error) {
    console.error("Error:", error.message);
  }
}

readData();
```

**Explanation:**

- `fs.readFile()` returns a Promise.
- `await` waits for that Promise to settle inside the async function.
- If successful, the file content is returned.
- If unsuccessful, an error is thrown and caught by `catch`.

**Why prefer Promise-based FS?**

- Cleaner code with async/await.
- Easier error handling.
- Avoids deeply nested callbacks.
- Works well with modern Node.js applications.

### C. Synchronous FS

Synchronous methods execute an operation and block the JavaScript thread until the operation finishes.

Example:

```js
import fs from "node:fs";

const data = fs.readFileSync("hello.txt", "utf-8");

console.log(data);
console.log("This runs after the file is read");
```

**Explanation:**

The next statement cannot execute until `readFileSync()` finishes.

**When should you use synchronous methods?**

- Small startup scripts.
- Simple command-line utilities.
- One-time configuration loading during startup.

Avoid synchronous file operations in request handlers because they can block the event loop and delay other users' requests.

### Comparison: Sync vs Async

| Feature | Synchronous | Asynchronous |
|---|---|---|
| Execution | Blocks the thread | Does not block while I/O is pending |
| Performance under concurrent requests | Can be poor | Usually better |
| Code style | Simple | Callback or Promise |
| Error handling | try/catch | Callback error or try/catch |
| Server applications | Usually avoid | Recommended |

**Important interview concept:** Asynchronous does not mean that Node.js executes every file operation in parallel on the JavaScript thread. Node.js delegates I/O work to the operating system or its underlying runtime facilities and handles completion asynchronously.

---

## 3. Reading Files

The `readFile()` method reads the complete contents of a file.

### Syntax

```js
fs.readFile(path, options, callback);
```

### Example: Callback-Based Reading

```js
import fs from "node:fs";

fs.readFile("hello.txt", "utf-8", (err, data) => {
  if (err) {
    console.log("Unable to read file:", err.message);
    return;
  }

  console.log(data);
});
```

### Example: Promise-Based Reading

```js
import fs from "node:fs/promises";

async function readFileData() {
  try {
    const data = await fs.readFile("hello.txt", "utf-8");
    console.log(data);
  } catch (error) {
    console.log(error.message);
  }
}

readFileData();
```

### Why use UTF-8?

By default, `readFile()` returns a Buffer when no encoding is provided.

```js
const data = await fs.readFile("hello.txt");

console.log(data); // Buffer
```

To receive readable text:

```js
const data = await fs.readFile("hello.txt", "utf-8");

console.log(data); // String
```

**Real-world use cases:**

- Reading configuration files.
- Loading JSON data.
- Reading application logs.
- Loading HTML templates.

---

## 4. Writing Files

The `writeFile()` method creates a new file or replaces the contents of an existing file.

### Syntax

```js
fs.writeFile(path, data, options);
```

### Example

```js
import fs from "node:fs/promises";

async function writeData() {
  try {
    await fs.writeFile("hello.txt", "Welcome to Node.js!");
    console.log("File written successfully");
  } catch (error) {
    console.log(error.message);
  }
}

writeData();
```

If `hello.txt` does not exist, Node.js creates it.

If it already exists, its previous contents are replaced by default.

### Writing JSON Data

```js
import fs from "node:fs/promises";

const user = {
  name: "Madhu",
  age: 22,
  role: "Developer"
};

await fs.writeFile(
  "user.json",
  JSON.stringify(user, null, 2)
);
```

**Explanation:**

- `JSON.stringify()` converts a JavaScript object into JSON text.
- `null, 2` formats the JSON with indentation.
- The file stores the resulting text.

To read it again:

```js
const data = await fs.readFile("user.json", "utf-8");

const userData = JSON.parse(data);

console.log(userData.name);
```

---

## 5. Appending Files

The `appendFile()` method adds new content to the end of an existing file without replacing its previous content.

### Example

```js
import fs from "node:fs/promises";

await fs.appendFile(
  "hello.txt",
  "\nLearning File System in Node.js"
);

console.log("Content appended successfully");
```

If the file does not exist, Node.js creates it.

### Real-World Example: Logging

```js
import fs from "node:fs/promises";

async function saveLog(message) {
  const log = `${new Date().toISOString()} - ${message}\n`;

  await fs.appendFile("app.log", log);
}

saveLog("Server started");
saveLog("User logged in");
```

**Difference between writeFile() and appendFile():**

| Method | Behaviour |
|---|---|
| `writeFile()` | Replaces existing content |
| `appendFile()` | Adds content at the end |

---

## 6. Deleting Files

The `unlink()` method deletes a file.

### Example

```js
import fs from "node:fs/promises";

async function deleteFile() {
  try {
    await fs.unlink("hello.txt");
    console.log("File deleted successfully");
  } catch (error) {
    console.log(error.message);
  }
}

deleteFile();
```

**Important:** `unlink()` is for deleting files, not directories.

For directories, Node.js provides methods such as `rmdir()` and `rm()`.

---

## 7. Renaming Files

The `rename()` method renames a file or moves it to another location.

### Syntax

```js
fs.rename(oldPath, newPath);
```

### Example

```js
import fs from "node:fs/promises";

await fs.rename("hello.txt", "welcome.txt");

console.log("File renamed successfully");
```

### Moving a File

```js
await fs.rename(
  "welcome.txt",
  "uploads/welcome.txt"
);
```

The destination directory must already exist.

---

## 8. Creating Directories

The `mkdir()` method creates a directory.

### Example

```js
import fs from "node:fs/promises";

await fs.mkdir("uploads");

console.log("Directory created");
```

### Creating Nested Directories

```js
await fs.mkdir("uploads/images/profile", {
  recursive: true
});
```

**What does recursive mean?**

It allows Node.js to create missing parent directories automatically.

Without `recursive: true`, creating nested directories can fail if their parent directories do not exist.

### Checking Whether a Directory Exists

A common approach is to use `access()`:

```js
import fs from "node:fs/promises";

try {
  await fs.access("uploads");
  console.log("Directory exists");
} catch {
  console.log("Directory does not exist");
}
```

For operations where you need to create a directory if missing, you can simply use:

```js
await fs.mkdir("uploads", { recursive: true });
```

---

## 9. Reading Directories

The `readdir()` method reads the contents of a directory.

### Example

```js
import fs from "node:fs/promises";

const files = await fs.readdir("uploads");

console.log(files);
```

Possible output:

```text
[
  'image.png',
  'document.pdf',
  'profile.jpg'
]
```

### Getting File and Directory Information

Use `withFileTypes: true` to receive `Dirent` objects.

```js
const items = await fs.readdir("uploads", {
  withFileTypes: true
});

for (const item of items) {
  if (item.isFile()) {
    console.log("File:", item.name);
  }

  if (item.isDirectory()) {
    console.log("Directory:", item.name);
  }
}
```

This is useful when building file managers and directory explorers.

---

## 10. Deleting Directories

Use `rmdir()` for empty directories.

```js
await fs.rmdir("uploads");
```

For removing a directory and its contents, use `rm()`:

```js
await fs.rm("uploads", {
  recursive: true,
  force: true
});
```

**Important:** Recursive deletion can permanently remove many files. Validate the target path carefully, especially when the path comes from user input.

---

## 11. Callback-Based vs Promise-Based FS

### Callback-Based Example

```js
import fs from "node:fs";

fs.writeFile("data.txt", "Hello Node.js", (err) => {
  if (err) {
    console.log(err);
    return;
  }

  console.log("File saved");
});
```

### Promise-Based Example

```js
import fs from "node:fs/promises";

async function saveFile() {
  try {
    await fs.writeFile("data.txt", "Hello Node.js");
    console.log("File saved");
  } catch (error) {
    console.log(error.message);
  }
}

saveFile();
```

### Which One Should You Learn?

Learn both because existing Node.js projects may use either style.

For new applications, Promise-based methods with async/await are generally easier to read and maintain.

---

## 12. File Uploads Basics

File uploading means transferring a file from a client (browser or mobile application) to a server.

For example, when a user uploads a profile picture, the server receives the file and stores it.

### Basic File Upload Workflow

1. User selects a file in the frontend.
2. Frontend sends the file to the backend.
3. Backend receives the uploaded file.
4. Backend validates the file.
5. Backend stores it in a directory or cloud storage.
6. Backend returns the file information or URL.

### Important Concepts

**Multipart/form-data:** A request format commonly used to send files and form fields together.

**Multer:** A popular Express middleware for handling `multipart/form-data` uploads.

**Upload directory:** A server-side directory used to store uploaded files.

**Cloud storage:** Services such as Amazon S3 or Cloudflare R2 can store files outside your application server.

### Example: File Upload Using Express and Multer

Install dependencies:

```bash
npm install express multer
```

Create `server.js`:

```js
import express from "express";
import multer from "multer";

const app = express();

const storage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, "uploads/");
  },

  filename: (req, file, cb) => {
    const uniqueName = `${Date.now()}-${file.originalname}`;
    cb(null, uniqueName);
  }
});

const upload = multer({
  storage,
  limits: {
    fileSize: 5 * 1024 * 1024
  }
});

app.post("/upload", upload.single("file"), (req, res) => {
  res.json({
    message: "File uploaded successfully",
    file: req.file
  });
});

app.listen(4000, () => {
  console.log("Server running on port 4000");
});
```

Before running the example, create the `uploads` directory:

```bash
mkdir uploads
```

### Frontend HTML

```html
<form action="http://localhost:4000/upload"
      method="POST"
      enctype="multipart/form-data">

  <input type="file" name="file" />

  <button type="submit">Upload</button>

</form>
```

### Understanding the Code

- `multer.diskStorage()` configures disk-based file storage.
- `destination` specifies where files are stored.
- `filename` specifies the saved filename.
- `upload.single("file")` accepts one file from the form field named `file`.
- `req.file` contains information about the uploaded file.
- `limits.fileSize` restricts the maximum file size to 5 MB.

**Security considerations:**

- Validate file size.
- Validate allowed file types; do not trust only the filename extension or client-provided MIME type.
- Generate safe server-side filenames.
- Prevent path traversal.
- Restrict access to uploaded files where appropriate.
- Do not execute uploaded files.
- Use cloud storage for production workloads when appropriate.

> Multer is an Express middleware, not a built-in Node.js module. It is included here because it is commonly used in real-world Node.js backend development.

---

## 13. Important FS Methods Cheat Sheet

| Method | Purpose |
|---|---|
| `readFile()` | Read a file |
| `readFileSync()` | Read a file synchronously |
| `writeFile()` | Write or replace file contents |
| `appendFile()` | Append content |
| `unlink()` | Delete a file |
| `rename()` | Rename or move a file |
| `mkdir()` | Create a directory |
| `readdir()` | Read directory contents |
| `rmdir()` | Remove an empty directory |
| `rm()` | Remove files or directories |
| `stat()` | Get file metadata |
| `access()` | Check accessibility |
| `copyFile()` | Copy a file |
| `open()` | Open a file and obtain a file handle |

---

## 14. Practical Project: Simple File Manager

Build a small file manager using Node.js.

### Project Features

- Create a text file.
- Read a file.
- Update file content.
- Append new content.
- Rename a file.
- Delete a file.
- List all files in a directory.

### Project Structure

```text
node-file-manager/
│
├── files/
│
├── index.js
│
└── package.json
```

### index.js

```js
import fs from "node:fs/promises";

const directory = "./files";

async function createFile(filename, content) {
  await fs.writeFile(`${directory}/${filename}`, content);
  console.log("File created");
}

async function readFileData(filename) {
  const data = await fs.readFile(
    `${directory}/${filename}`,
    "utf-8"
  );

  console.log(data);
}

async function appendData(filename, content) {
  await fs.appendFile(
    `${directory}/${filename}`,
    `\n${content}`
  );

  console.log("Content appended");
}

async function renameFile(oldName, newName) {
  await fs.rename(
    `${directory}/${oldName}`,
    `${directory}/${newName}`
  );

  console.log("File renamed");
}

async function deleteFile(filename) {
  await fs.unlink(`${directory}/${filename}`);
  console.log("File deleted");
}

async function listFiles() {
  const files = await fs.readdir(directory);
  console.log(files);
}

async function main() {
  await fs.mkdir(directory, { recursive: true });

  await createFile("notes.txt", "Learning Node.js FS");

  await readFileData("notes.txt");

  await appendData("notes.txt", "Learning file operations");

  await renameFile("notes.txt", "node-notes.txt");

  await listFiles();

  // Uncomment to delete the file:
  // await deleteFile("node-notes.txt");
}

main().catch(console.error);
```

Run:

```bash
node index.js
```

**Learning outcome:** You will understand how backend applications manage files and directories using Node.js.

---

## 15. Interview Questions and Answers

### Q1. What is the FS module in Node.js?

The File System module is a built-in Node.js module that provides methods to interact with files and directories, including reading, writing, updating, deleting, and renaming files.

### Q2. Is the FS module built into Node.js?

Yes. It is a core module, so no external installation is required.

### Q3. What is the difference between readFile() and readFileSync()?

`readFile()` is asynchronous and does not block the JavaScript thread while waiting for I/O. `readFileSync()` blocks execution until the file operation finishes.

### Q4. What is the difference between writeFile() and appendFile()?

`writeFile()` replaces existing file content by default, whereas `appendFile()` adds new content at the end.

### Q5. What happens if we read a file without specifying an encoding?

Node.js returns the file contents as a Buffer.

### Q6. What is a Buffer?

A Buffer is a Node.js object used to represent binary data, such as image files, audio files, and raw file contents.

### Q7. What is the difference between callback-based and Promise-based FS?

Callback-based methods handle completion through callback functions. Promise-based methods return Promises and can be used with async/await.

### Q8. Why should synchronous FS methods be avoided in server request handlers?

They block the JavaScript thread while the operation runs, which can delay other requests.

### Q9. What is the purpose of mkdir()?

It creates a directory. Its `recursive` option allows creation of nested directories.

### Q10. What is the purpose of readdir()?

It reads the contents of a directory and returns its entries.

### Q11. What is the difference between unlink() and rm()?

`unlink()` removes a file. `rm()` can remove files and directories, including directories recursively when configured.

### Q12. What is the purpose of stat()?

It returns metadata about a file or directory, such as size, timestamps, and whether the path represents a file or directory.

### Q13. What is Multer?

Multer is Express middleware used to handle `multipart/form-data`, especially file uploads.

### Q14. What is multipart/form-data?

It is an HTTP form encoding format that allows files and regular form fields to be sent in the same request.

### Q15. Should uploaded files always be stored locally?

No. Files can be stored locally or in cloud storage services such as Amazon S3 and Cloudflare R2. Cloud storage is often more suitable for scalable production applications.

---

## 16. Practice Tasks

### Beginner Level

- [ ] Create a file using `writeFile()`.
- [ ] Read the file using `readFile()`.
- [ ] Append a new line.
- [ ] Rename the file.
- [ ] Delete the file.

### Intermediate Level

- [ ] Create nested directories.
- [ ] List all files inside a directory.
- [ ] Read and write JSON files.
- [ ] Build a simple log management system.
- [ ] Copy files using `copyFile()`.

### Advanced Level

- [ ] Build a CLI-based file manager.
- [ ] Build an Express file upload API.
- [ ] Add file size validation.
- [ ] Add file type validation.
- [ ] Store uploaded files using Cloudflare R2 or Amazon S3.

---

## 17. Final Revision

Remember these concepts:

1. `fs` is a built-in Node.js module.
2. Node.js supports synchronous, callback-based, and Promise-based file operations.
3. `readFile()` reads data.
4. `writeFile()` creates or replaces file content.
5. `appendFile()` adds content.
6. `unlink()` deletes files.
7. `rename()` renames or moves files.
8. `mkdir()` creates directories.
9. `readdir()` lists directory contents.
10. Multer handles file uploads in Express applications.

**Recommended learning approach:** Practise Promise-based FS methods first, understand callback-based methods, and learn synchronous methods so you can identify when they are appropriate.

**Next Module:** Module 5 — Streams and Buffers in Node.js.