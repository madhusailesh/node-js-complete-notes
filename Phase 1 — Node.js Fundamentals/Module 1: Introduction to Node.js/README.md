# Module 1: Introduction to Node.js

## 1. What is Node.js?

### Definition

**Node.js is an open-source, cross-platform JavaScript runtime environment that allows developers to execute JavaScript code outside a web browser.**

It is built on Google's **V8 JavaScript Engine**, which is responsible for executing JavaScript code.

Node.js allows developers to use JavaScript for backend development, server-side applications, APIs, command-line tools, real-time applications, and more.

### Understanding Node.js

Before Node.js, JavaScript was primarily used inside web browsers to make web pages interactive.

For example:
- Handling button clicks.
- Validating forms.
- Updating HTML content.
- Manipulating the DOM.

With Node.js, JavaScript can also:
- Create web servers.
- Read and write files.
- Connect to databases.
- Build REST APIs.
- Handle authentication.
- Perform backend operations.

### Example

Create a file named `hello.js`.

```javascript
console.log("Hello, Node.js!");
```

Run it using:

```bash
node hello.js
```

Output:

```text
Hello, Node.js!
```

The JavaScript code is executed directly by Node.js without requiring a browser.

### Important Points

- Node.js is a runtime environment, not a programming language.
- Node.js uses JavaScript as its primary programming language.
- It is built on the V8 JavaScript Engine.
- It is open-source and cross-platform.
- It is commonly used for backend development.

---

## 2. Why Node.js?

Before Node.js, backend development commonly involved languages such as PHP, Java, Python, and Ruby.

Node.js made it possible to use JavaScript on both the frontend and backend.

### Major Reasons to Use Node.js

**1. JavaScript Everywhere**

Developers can use JavaScript for both frontend and backend development.

Example:

- Frontend: React.js / Next.js
- Backend: Node.js / Express.js
- Database: MongoDB

This reduces the need to learn multiple programming languages for full-stack development.

**2. Non-Blocking I/O**

Node.js can handle multiple I/O operations without blocking the main JavaScript execution thread while waiting for those operations to complete.

Example:

A server can start reading a file and continue processing another request instead of waiting for the file operation to finish.

**3. High Performance**

Node.js uses Google's V8 engine, which compiles JavaScript into machine code for execution.

It is particularly effective for I/O-intensive applications.

**4. Event-Driven Architecture**

Node.js uses events and callbacks to manage asynchronous operations.

This makes it suitable for applications involving many concurrent connections.

**5. Large Ecosystem**

Node.js has npm (Node Package Manager), which provides access to a huge collection of reusable packages.

Examples:
- Express.js – Backend web framework.
- Mongoose – MongoDB object modeling.
- Socket.IO – Real-time communication.
- jsonwebtoken – JWT authentication.
- bcrypt – Password hashing.

**6. Cross-Platform**

Node.js works on:

- Windows
- Linux
- macOS

### Where is Node.js Useful?

- REST API development.
- Real-time chat applications.
- E-commerce backend systems.
- Streaming applications.
- Microservices.
- Command-line tools.

### Important Limitation

Node.js is not automatically the best choice for every application.

CPU-intensive tasks, such as heavy mathematical calculations, image processing, and large-scale computation, can block the JavaScript event loop if executed directly on the main thread.

For such workloads, developers can use Worker Threads, child processes, or external processing services.

---

## 3. Node.js vs JavaScript

These two terms are related but are not the same.

| JavaScript | Node.js |
|---|---|
| Programming language. | JavaScript runtime environment. |
| Defines the language syntax and features. | Provides an environment to execute JavaScript outside browsers. |
| Can run in browsers and other runtimes. | Runs JavaScript outside the browser. |
| Provides language features such as functions, objects, and promises. | Provides additional APIs such as file system, HTTP, and operating system access. |
| Does not itself provide a runtime environment. | Uses the V8 engine and additional runtime components. |

### Example

JavaScript:

```javascript
const name = "Madhu";

function greet() {
    console.log(`Hello ${name}`);
}

greet();
```

This is JavaScript code.

When we execute this code using Node.js:

```bash
node app.js
```

Node.js provides the runtime environment that executes the JavaScript.

### Remember

JavaScript is the language, whereas Node.js is one environment in which JavaScript can run.

---

## 4. Node.js vs Browser JavaScript

JavaScript can execute in two major environments:

1. Browser environment.
2. Node.js environment.

Although the JavaScript language is the same, the available APIs and execution environments are different.

### Comparison

| Feature | Browser JavaScript | Node.js |
|---|---|---|
| Execution environment | Web browser | Node.js runtime |
| JavaScript engine | Browser-dependent (V8 in Chrome) | V8 |
| DOM manipulation | Available | Not available by default |
| Window object | Available | Not available by default |
| Document object | Available | Not available by default |
| File system access | Restricted and permission-based browser APIs | Available through `fs` module |
| HTTP requests | Fetch API | Fetch API and HTTP modules |
| Backend development | Not directly used as a server runtime | Commonly used |
| Operating system access | Restricted | Available through built-in modules |

### Browser JavaScript Example

```javascript
document.getElementById("title").innerText = "Hello";
```

This works in a browser because the browser provides the DOM API.

### Node.js Example

```javascript
const fs = require("fs");

fs.writeFileSync("hello.txt", "Hello from Node.js");

console.log("File created successfully");
```

This works in Node.js because it provides the File System API.

### Important Interview Question

**Q. Can we use `document` or `window` in Node.js?**

Answer:

No, not by default. These objects are provided by the browser environment, not by the standard Node.js runtime.

Node.js provides its own global objects and APIs, such as:

- `global`
- `process`
- `Buffer`
- `console`
- `setTimeout`

---

## 5. Node.js Architecture

Node.js follows an event-driven, non-blocking I/O architecture.

It uses several important components to execute JavaScript and handle asynchronous operations.

### Main Components

1. V8 JavaScript Engine.
2. Libuv.
3. Event Loop.
4. Event Queue.
5. Thread Pool.
6. Node.js APIs and bindings.

### Architecture Diagram

```text
              NODE.JS APPLICATION
                       |
                       v
              JAVASCRIPT CODE
                       |
                       v
              NODE.JS RUNTIME
                       |
          +------------+------------+
          |                         |
          v                         v
     V8 ENGINE                    LIBUV
          |                         |
          v                         v
   Execute JS Code              Event Loop
                                    |
                         +----------+----------+
                         |                     |
                         v                     v
                    OS Async I/O           Thread Pool
                         |                     |
                         +----------+----------+
                                    |
                                    v
                             Completion Queue
                                    |
                                    v
                              Event Loop
                                    |
                                    v
                         Execute Callback in JS
```

### How Does It Work?

Consider a file-reading operation.

**Step 1:** JavaScript code requests a file operation.

**Step 2:** Node.js receives the operation through its File System API.

**Step 3:** The operation is handled through the runtime's underlying mechanisms. For asynchronous file-system operations, libuv commonly uses its thread pool.

**Step 4:** JavaScript continues executing other code instead of waiting for the file operation.

**Step 5:** When the file operation completes, its callback becomes eligible for execution.

**Step 6:** The event loop processes the callback when the JavaScript execution thread is available.

### Example

```javascript
const fs = require("fs");

console.log("Start");

fs.readFile("hello.txt", "utf8", (err, data) => {
    if (err) {
        console.log(err);
        return;
    }

    console.log(data);
});

console.log("End");
```

Expected output:

```text
Start
End
Content of hello.txt
```

The file-reading operation does not block the execution of the next statement.

---

## 6. V8 JavaScript Engine

### Definition

V8 is an open-source JavaScript engine developed by Google.

It is written primarily in C++ and is used to execute JavaScript code.

Node.js uses V8 as its JavaScript execution engine.

### What Does V8 Do?

V8 is responsible for:

1. Parsing JavaScript code.
2. Creating an Abstract Syntax Tree (AST).
3. Compiling JavaScript using Ignition and TurboFan.
4. Executing JavaScript code.
5. Managing memory.
6. Performing garbage collection.

### How V8 Works

```text
JavaScript Source Code
          |
          v
       Parser
          |
          v
 Abstract Syntax Tree
          |
          v
 Ignition Interpreter
          |
          v
     Bytecode
          |
          v
  TurboFan Compiler
          |
          v
 Optimized Machine Code
          |
          v
      Execution
```

Note: Modern V8 execution is more sophisticated than this simplified flow. It uses interpretation, profiling, optimization, and deoptimization as needed.

### Important Components

**1. Parser**

Reads JavaScript source code and converts it into an internal representation.

**2. Abstract Syntax Tree (AST)**

Represents the structure of JavaScript code in a tree-like format.

**3. Ignition**

V8's interpreter that generates and executes bytecode.

**4. TurboFan**

V8's optimizing compiler that can compile frequently executed code into optimized machine code.

**5. Garbage Collector**

Automatically manages memory by identifying and reclaiming memory that is no longer needed.

### Important Interview Question

**Q. Is Node.js a JavaScript engine?**

Answer:

No. Node.js is a runtime environment, while V8 is the JavaScript engine used by Node.js to execute JavaScript code.

---

## 7. Libuv

### Definition

Libuv is a cross-platform C library that provides asynchronous I/O capabilities and an event loop for Node.js.

It plays an important role in Node.js's non-blocking architecture.

### Why Do We Need Libuv?

JavaScript execution itself is primarily single-threaded in a Node.js environment.

However, backend applications need to handle:

- File operations.
- Network communication.
- DNS lookup.
- Timers.
- Multiple asynchronous operations.

Libuv helps manage these operations without unnecessarily blocking the JavaScript execution thread.

### Main Responsibilities of Libuv

1. Event loop management.
2. Thread pool management.
3. Asynchronous file system operations.
4. Network I/O handling.
5. Timer management.
6. Asynchronous DNS operations.

### Libuv Thread Pool

Libuv maintains a worker thread pool for certain operations.

By default, its size is 4 threads.

It can be configured using:

```bash
UV_THREADPOOL_SIZE=8 node app.js
```

On Windows PowerShell:

```powershell
$env:UV_THREADPOOL_SIZE=8
node app.js
```

The thread pool is commonly used for:

- File system operations.
- Some DNS operations.
- Certain cryptographic operations.
- Some compression operations.

Not every asynchronous operation uses the thread pool. Network I/O is generally handled using operating-system asynchronous I/O mechanisms.

### Important Interview Question

**Q. What is the difference between V8 and Libuv?**

| V8 | Libuv |
|---|---|
| JavaScript engine. | C library used by Node.js. |
| Executes JavaScript. | Handles event loop and asynchronous I/O mechanisms. |
| Manages JavaScript execution and memory. | Provides thread pool and OS-level I/O integration. |
| Developed by Google. | Developed as a separate open-source library. |

Remember:

V8 executes JavaScript, while Libuv helps Node.js handle asynchronous operations.

---

## 8. Single-Threaded Architecture

### Definition

Node.js executes JavaScript code on a single main thread by default.

This means JavaScript instructions are executed one at a time on that thread.

However, Node.js itself is not entirely single-threaded.

It uses additional threads through libuv's thread pool and supports Worker Threads for parallel JavaScript execution.

### How Does It Work?

Consider this code:

```javascript
console.log("First");

console.log("Second");

console.log("Third");
```

Output:

```text
First
Second
Third
```

The statements execute sequentially on the main JavaScript thread.

### What Happens With Multiple Requests?

Suppose a Node.js server receives 100 requests.

Node.js can manage asynchronous operations for many requests without creating one JavaScript thread per request.

For example:

- Request 1 starts a database operation.
- Request 2 starts a file operation.
- Request 3 performs another operation.

While asynchronous operations are pending, the main JavaScript thread can continue processing other work.

### Advantages

- Lower overhead than creating a separate thread for every request.
- Efficient handling of I/O-heavy workloads.
- Simplified programming model for many asynchronous operations.

### Limitation

CPU-intensive synchronous code can block the main JavaScript thread.

Example:

```javascript
console.log("Start");

let result = 0;

for (let i = 0; i < 10000000000; i++) {
    result += i;
}

console.log("End");
```

During this calculation, the main JavaScript thread cannot process other JavaScript callbacks.

### Solution

For CPU-intensive tasks, use:

- Worker Threads.
- Child Processes.
- Separate microservices.

### Interview Question

**Q. Is Node.js completely single-threaded?**

Answer:

No. Node.js executes JavaScript on a main thread by default, but its runtime uses additional threads for certain operations through libuv's thread pool. It also supports Worker Threads for parallel JavaScript execution.

---

## 9. Event-Driven Architecture

### Definition

Event-driven architecture is a programming approach in which the execution of certain operations is triggered by events.

An event can represent something that happens in an application.

Examples:

- A user clicks a button.
- A server receives a request.
- A file finishes reading.
- A timer expires.
- A database operation completes.

Node.js heavily uses an event-driven programming model.

### How Does It Work?

1. An event or asynchronous operation is initiated.
2. A listener or callback is registered.
3. The event or operation occurs.
4. The callback becomes eligible for execution.
5. The callback executes when the event loop processes it.

### Example Using EventEmitter

Node.js provides a built-in module called `events`.

```javascript
const EventEmitter = require("events");

const eventEmitter = new EventEmitter();

// Register an event listener
eventEmitter.on("greet", () => {
    console.log("Hello! Welcome to Node.js");
});

// Trigger the event
eventEmitter.emit("greet");
```

Output:

```text
Hello! Welcome to Node.js
```

### Explanation

- `EventEmitter`: Creates an event emitter.
- `on()`: Registers an event listener.
- `"greet"`: Name of the event.
- `emit()`: Triggers the event.

### Important Methods

| Method | Description |
|---|---|
| `on()` | Registers an event listener. |
| `emit()` | Triggers an event. |
| `once()` | Executes a listener only once. |
| `off()` | Removes a listener. |
| `removeAllListeners()` | Removes all listeners for an event or all events. |

### Real-World Example

In an e-commerce application:

- User places an order.
- Order event is triggered.
- Payment processing starts.
- Confirmation email is sent.
- Inventory is updated.

This approach helps separate different application responsibilities.

---

## 10. Non-Blocking I/O

### Definition

Non-blocking I/O means an application can initiate an input/output operation and continue executing other code without waiting for that operation to finish.

I/O operations include:

- Reading files.
- Writing files.
- Database communication.
- Network requests.
- API calls.

### Blocking vs Non-Blocking I/O

**Blocking I/O**

The execution waits until the operation completes before moving to the next statement.

Example:

```javascript
const fs = require("fs");

console.log("Start");

const data = fs.readFileSync("hello.txt", "utf8");

console.log(data);

console.log("End");
```

Output:

```text
Start
File content
End
```

Here, `readFileSync()` blocks the main JavaScript thread until the file is read.

**Non-Blocking I/O**

The application initiates the operation and continues executing other statements.

Example:

```javascript
const fs = require("fs");

console.log("Start");

fs.readFile("hello.txt", "utf8", (err, data) => {
    if (err) {
        console.log(err);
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
File content
```

The callback executes after the asynchronous file operation completes.

### Comparison

| Blocking I/O | Non-Blocking I/O |
|---|---|
| Waits for the operation to finish. | Does not wait synchronously. |
| Blocks the executing thread. | Allows other JavaScript work to continue. |
| Can reduce concurrency. | Supports high concurrency for I/O workloads. |
| Example: `readFileSync()` | Example: `readFile()` |

### Important Interview Question

**Q. Why is non-blocking I/O important in Node.js?**

Answer:

Non-blocking I/O allows Node.js to handle multiple concurrent I/O operations without blocking the main JavaScript execution thread while waiting for each operation. This makes Node.js efficient for I/O-intensive applications such as APIs, chat applications, and network services.

---

## 11. Node.js Use Cases

Node.js is widely used in modern backend and full-stack development.

### 1. REST API Development

Node.js can be used to create APIs that communicate with frontend applications.

Example technologies:

- Node.js
- Express.js
- MongoDB

### 2. Real-Time Applications

Node.js is useful for applications that require instant communication.

Examples:

- Chat applications.
- Live notifications.
- Collaborative applications.
- Online gaming communication.

Technology: Socket.IO.

### 3. E-Commerce Applications

Node.js can handle:

- User authentication.
- Product management.
- Shopping carts.
- Orders.
- Payment gateway integration.

### 4. Streaming Applications

Node.js supports streaming data instead of requiring an entire file to be loaded into memory.

Examples:

- Video streaming services.
- Audio streaming.
- Large file transfers.

### 5. Microservices

Node.js can be used to develop small, independently deployable backend services.

### 6. Command-Line Applications

Node.js can execute scripts and build command-line tools.

### 7. Backend for Full-Stack Applications

Node.js can power backend services for applications built with:

- React.
- Next.js.
- Angular.
- Vue.js.

### When Should You Avoid Node.js?

Node.js may not be the ideal choice when an application primarily requires intensive CPU calculations on the main JavaScript thread.

Examples:

- Large scientific computations.
- Heavy mathematical simulations.
- CPU-intensive image processing.

Other technologies or a separate worker-based architecture may be more suitable.

---

## 12. Installing Node.js

### Step 1: Download Node.js

Visit the official website:

https://nodejs.org/

Download the **LTS (Long-Term Support)** version.

LTS versions are generally recommended for stable development environments.

### Step 2: Install Node.js

For Windows:

1. Download the Windows installer.
2. Open the installer.
3. Accept the license agreement.
4. Keep the default installation options.
5. Complete the installation.

The installer normally includes npm.

### Step 3: Verify Installation

Open PowerShell or the terminal.

Check Node.js version:

```bash
node -v
```

Check npm version:

```bash
npm -v
```

Example output:

```text
v22.x.x
10.x.x
```

The exact versions depend on the installed release.

### Step 4: Verify Node.js Execution

Create `app.js`:

```javascript
console.log("Node.js is working!");
```

Run:

```bash
node app.js
```

Output:

```text
Node.js is working!
```

### Important Commands

| Command | Purpose |
|---|---|
| `node -v` | Check Node.js version. |
| `npm -v` | Check npm version. |
| `node app.js` | Execute a JavaScript file. |
| `node --help` | Display Node.js help. |
| `node --version` | Display Node.js version. |

---

## 13. Node.js REPL

### Definition

REPL stands for:

**Read – Eval – Print – Loop**

It is an interactive environment provided by Node.js that allows developers to execute JavaScript statements directly in the terminal.

Instead of creating a JavaScript file, you can test code immediately.

### How to Open REPL?

Run:

```bash
node
```

You will see a prompt similar to:

```text
>
```

Now you can execute JavaScript.

### Example 1: Basic Calculation

```javascript
10 + 20
```

Output:

```text
30
```

### Example 2: Variables

```javascript
const name = "Madhu";
```

```javascript
name
```

Output:

```text
'Madhu'
```

### Example 3: Functions

```javascript
function add(a, b) {
    return a + b;
}
```

```javascript
add(10, 20)
```

Output:

```text
30
```

### Example 4: Arrays

```javascript
const numbers = [10, 20, 30];

numbers.reduce((a, b) => a + b, 0);
```

Output:

```text
60
```

### REPL Commands

| Command | Description |
|---|---|
| `.help` | Displays available REPL commands. |
| `.exit` | Exits the REPL. |
| `.clear` | Clears the current context. |
| `.save filename` | Saves the current REPL session to a file. |
| `.load filename` | Loads a JavaScript file into the REPL. |

### When to Use REPL?

- Testing JavaScript expressions.
- Practicing JavaScript concepts.
- Debugging small code snippets.
- Testing built-in Node.js modules.
- Learning new JavaScript methods.

---

## 14. Running JavaScript Files in Node.js

Node.js allows developers to execute JavaScript files directly from the terminal.

### Step 1: Create a Project Folder

```bash
mkdir node-learning
cd node-learning
```

### Step 2: Create a JavaScript File

Create a file:

```text
app.js
```

### Step 3: Write JavaScript Code

```javascript
const name = "Madhu";
const age = 22;

function introduce() {
    console.log(`My name is ${name}`);
    console.log(`My age is ${age}`);
}

introduce();
```

### Step 4: Execute the File

```bash
node app.js
```

Output:

```text
My name is Madhu
My age is 22
```

### Passing Command-Line Arguments

Node.js provides `process.argv` to access command-line arguments.

Example:

```javascript
console.log(process.argv);
```

Run:

```bash
node app.js Madhu 22
```

`process.argv` contains an array with:

- `process.argv[0]`: Node.js executable path.
- `process.argv[1]`: Executed JavaScript file path.
- `process.argv[2]`: First user-provided argument.
- `process.argv[3]`: Second user-provided argument.

Example:

```javascript
const name = process.argv[2];
const age = process.argv[3];

console.log(`Name: ${name}`);
console.log(`Age: ${age}`);
```

Output:

```text
Name: Madhu
Age: 22
```

---

## 15. npm (Node Package Manager)

### Definition

npm stands for **Node Package Manager**.

It is the default package manager distributed with Node.js.

npm helps developers install, manage, update, and share reusable JavaScript packages.

### Why Do We Need npm?

Imagine building a backend application.

You may need:

- Express.js for creating servers.
- Mongoose for MongoDB integration.
- bcrypt for password hashing.
- jsonwebtoken for authentication.

Instead of writing everything from scratch, you can install these packages using npm.

### Important npm Concepts

**1. Package**

A package is reusable code that can be installed and used in a project.

Example: Express.js.

**2. package.json**

This file contains project information and configuration.

It commonly stores:

- Project name.
- Version.
- Scripts.
- Dependencies.
- Development dependencies.

**3. node_modules**

This directory contains the installed packages and their dependencies.

**4. package-lock.json**

This file records the exact dependency versions and dependency tree resolved during installation.

It helps maintain consistent installations across different environments.

### Initialize an npm Project

```bash
npm init
```

This starts an interactive process to create `package.json`.

Alternatively:

```bash
npm init -y
```

This creates `package.json` using default values.

### Installing Packages

Install Express.js:

```bash
npm install express
```

Short form:

```bash
npm i express
```

This installs Express.js and adds it to the project's dependencies.

### Installing Development Dependencies

```bash
npm install nodemon --save-dev
```

Or:

```bash
npm install nodemon -D
```

Development dependencies are packages generally required during development rather than at runtime.

### Installing All Dependencies

```bash
npm install
```

This installs dependencies listed in the project's package configuration.

### Removing Packages

```bash
npm uninstall express
```

### Updating Packages

```bash
npm update
```

### Important npm Commands

| Command | Purpose |
|---|---|
| `npm init` | Initialize a project. |
| `npm init -y` | Initialize with default settings. |
| `npm install` | Install project dependencies. |
| `npm install express` | Install a package. |
| `npm install -D nodemon` | Install a development dependency. |
| `npm uninstall express` | Remove a package. |
| `npm update` | Update dependencies within allowed version ranges. |
| `npm list` | Display installed packages. |
| `npm run dev` | Execute the `dev` script. |

### Example package.json

```json
{
  "name": "node-learning",
  "version": "1.0.0",
  "description": "Learning Node.js",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0"
  }
}
```

Note: The package versions above are illustrative.

Now execute:

```bash
npm start
```

Or:

```bash
npm run dev
```

The corresponding script will execute.

---

## 16. npx Introduction

### Definition

npx is a command-line tool distributed with modern npm versions.

It allows developers to execute package binaries without manually installing them globally.

It can execute binaries from local project dependencies or obtain packages from the npm registry when needed.

### Why Do We Need npx?

Suppose you want to use a package's command-line tool.

Traditionally, you might install it globally:

```bash
npm install -g create-react-app
```

Then execute:

```bash
create-react-app my-app
```

Using npx, you can execute a package without a separate global installation:

```bash
npx create-react-app my-app
```

For modern React projects, Vite is also a popular choice:

```bash
npm create vite@latest my-app
```

### npm vs npx

| npm | npx |
|---|---|
| Package manager. | Package execution tool. |
| Installs and manages packages. | Executes package binaries. |
| Commonly used to install dependencies. | Commonly used to run CLI tools. |
| Example: `npm install express` | Example: `npx nodemon app.js` |

### Practical Example

Install nodemon locally:

```bash
npm install -D nodemon
```

Execute it:

```bash
npx nodemon app.js
```

Nodemon automatically restarts the application when it detects changes to watched files.

### Important Note

Modern npm includes npx functionality. Depending on the npm version, npx is implemented through npm's execution command.

---

# 17. Important Interview Questions and Answers

### Q1. What is Node.js?

Node.js is an open-source, cross-platform JavaScript runtime environment built on Google's V8 engine. It allows JavaScript to execute outside the browser and is widely used for backend and server-side development.

### Q2. Is Node.js a programming language?

No. Node.js is a runtime environment. JavaScript is the programming language used with Node.js.

### Q3. Is Node.js single-threaded?

JavaScript execution normally happens on a single main thread. However, Node.js uses additional threads through libuv's thread pool and supports Worker Threads.

### Q4. What is V8?

V8 is Google's open-source JavaScript engine. It parses, compiles, and executes JavaScript code. Node.js uses V8 to execute JavaScript.

### Q5. What is Libuv?

Libuv is a cross-platform C library that provides Node.js with an event loop, thread pool, and asynchronous I/O capabilities.

### Q6. What is the event loop?

The event loop is a mechanism provided by the Node.js runtime that coordinates the execution of asynchronous callbacks and other scheduled work.

### Q7. What is non-blocking I/O?

Non-blocking I/O allows an application to initiate an I/O operation and continue executing other code instead of waiting synchronously for that operation to finish.

### Q8. What is the difference between synchronous and asynchronous operations?

Synchronous operations execute in a blocking manner, whereas asynchronous operations allow the program to continue while an operation is pending.

### Q9. What is REPL?

REPL stands for Read, Eval, Print, Loop. It is an interactive environment used to execute JavaScript directly in the terminal.

### Q10. What is npm?

npm stands for Node Package Manager. It is used to install, manage, and share JavaScript packages.

### Q11. What is npx?

npx is a tool that allows developers to execute package binaries without manually installing them globally.

### Q12. What is package.json?

package.json is a project configuration file that stores project metadata, scripts, dependencies, and other package-related information.

### Q13. What is node_modules?

node_modules is the directory where npm installs project dependencies and their required packages.

### Q14. What is the difference between package.json and package-lock.json?

package.json declares project dependencies and version requirements, whereas package-lock.json records the exact resolved dependency versions and dependency tree.

### Q15. Why is Node.js suitable for real-time applications?

Node.js supports event-driven, non-blocking I/O and can efficiently manage many concurrent connections. This makes it useful for chat applications, notifications, and real-time communication systems.

### Q16. Can Node.js handle CPU-intensive operations?

Yes, but CPU-intensive synchronous operations can block the main JavaScript thread. Worker Threads or separate processes can be used to execute such tasks without blocking the main thread.

### Q17. What is the default libuv thread pool size?

The default libuv thread pool size is 4. It can be configured using the `UV_THREADPOOL_SIZE` environment variable.

### Q18. Does Node.js have access to the DOM?

No. Node.js does not provide the browser DOM API by default.

---

# 18. Important Differences for Quick Revision

| Concept A | Concept B | Main Difference |
|---|---|---|
| JavaScript | Node.js | Language vs Runtime |
| Node.js | V8 | Runtime vs JavaScript Engine |
| V8 | Libuv | JavaScript execution vs Async I/O infrastructure |
| Blocking I/O | Non-Blocking I/O | Waits vs Continues execution |
| Synchronous | Asynchronous | Blocking execution vs Deferred completion |
| npm | npx | Package management vs Package execution |
| Browser JS | Node.js JS | Browser environment vs Server/runtime environment |
| Single-threaded JS | Worker Threads | Main-thread execution vs Parallel JS execution |

---

# 19. Practical Tasks

Complete these tasks before moving to Module 2.

- [ ] Install Node.js LTS.
- [ ] Verify Node.js and npm versions.
- [ ] Execute your first JavaScript file using Node.js.
- [ ] Practice JavaScript expressions in Node.js REPL.
- [ ] Create a project using `npm init -y`.
- [ ] Understand the `package.json` file.
- [ ] Install Express.js using npm.
- [ ] Install Nodemon as a development dependency.
- [ ] Execute a package using npx.
- [ ] Practice synchronous and asynchronous file reading.
- [ ] Create a custom event using EventEmitter.

### Mini Project: Basic Node.js Information

Create `app.js`:

```javascript
console.log("Welcome to Node.js");

console.log("Node Version:", process.version);

console.log("Platform:", process.platform);

console.log("Architecture:", process.arch);

console.log("Process ID:", process.pid);

console.log("Current Directory:", process.cwd());
```

Execute:

```bash
node app.js
```

This mini project introduces the Node.js `process` global object and basic runtime information.

---

# 20. Final Revision: What You Must Remember

1. Node.js is a JavaScript runtime environment.
2. Node.js is built on Google's V8 JavaScript engine.
3. V8 executes JavaScript code.
4. Libuv provides the event loop and asynchronous I/O infrastructure.
5. Node.js executes JavaScript on a main thread by default.
6. Libuv uses a thread pool for certain asynchronous operations.
7. Node.js follows an event-driven architecture.
8. Non-blocking I/O allows other work to continue while I/O operations are pending.
9. Node.js is especially suitable for I/O-intensive applications.
10. REPL means Read, Eval, Print, Loop.
11. npm manages packages and dependencies.
12. npx executes package binaries.
13. `package.json` stores project configuration and dependency information.
14. `package-lock.json` records resolved dependency versions.
15. `node_modules` contains installed packages.

**Module 1 Complete — Introduction to Node.js**

Next Module: Node.js Core Modules and File System (fs).