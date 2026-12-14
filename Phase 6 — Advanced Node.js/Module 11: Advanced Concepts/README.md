# Module 11: Advanced Node.js Concepts — Complete Backend Notes

## 1. Introduction to Advanced Node.js

Node.js is built on the V8 JavaScript engine and uses an event-driven, non-blocking I/O model.

It is particularly useful for applications that handle:

- Multiple API requests.
- Database operations.
- File uploads and downloads.
- Real-time communication.
- Network operations.
- Background jobs.

However, JavaScript execution on the main thread is generally single-threaded.

For CPU-intensive work, Node.js provides additional mechanisms such as Worker Threads and Child Processes.

### Important Advanced Concepts

| Concept | Purpose |
|---|---|
| Streams | Process data in chunks |
| Buffer | Handle binary data |
| Piping | Connect streams |
| Backpressure | Control data flow |
| EventEmitter | Handle event-driven communication |
| Worker Threads | Run JavaScript in parallel threads |
| Child Processes | Execute separate processes |
| Clustering | Utilize multiple CPU cores |
| Garbage Collection | Reclaim unused memory |
| Profiling | Identify performance bottlenecks |

---

# 2. Streams in Node.js

## What Are Streams?

Streams are objects used to read or write data continuously in smaller chunks instead of loading the entire data into memory.

For example, consider downloading a 2 GB video file.

Without streams:

```javascript
import { readFile } from "fs/promises";

const data = await readFile("video.mp4");

console.log(data);
```

This loads the entire file into memory.

With streams:

```javascript
import { createReadStream } from "fs";

const stream = createReadStream("video.mp4");

stream.on("data", (chunk) => {
  console.log("Received chunk:", chunk.length);
});
```

The file is processed in chunks.

### Why Are Streams Important?

- Lower memory consumption for large files.
- Efficient file processing.
- Faster data transfer in many pipelines.
- Useful for video and audio streaming.
- Useful for HTTP requests and responses.
- Support processing data before the entire input is available.

### Real-World Examples

- Uploading large files.
- Downloading documents.
- Streaming videos.
- Reading large CSV files.
- Processing logs.
- Transferring data between servers.

## How Streams Work

```text
Large File
    |
    v
Readable Stream
    |
    v
Small Chunks
    |
    v
Processing
    |
    v
Destination
```

Instead of loading the complete file, Node.js reads and processes manageable chunks.

---

# 3. Types of Streams

Node.js provides four main types of streams.

1. Readable Streams
2. Writable Streams
3. Duplex Streams
4. Transform Streams

## 3.1 Readable Streams

A readable stream is used to read data from a source.

Examples:

- Reading files.
- Receiving HTTP request bodies.
- Reading data from a network connection.

### Example: Reading a File

```javascript
import { createReadStream } from "fs";

const readable = createReadStream("input.txt", {
  encoding: "utf-8"
});

readable.on("data", (chunk) => {
  console.log("Chunk:", chunk);
});

readable.on("end", () => {
  console.log("Reading completed");
});

readable.on("error", (error) => {
  console.error("Error:", error);
});
```

### Important Events

| Event | Meaning |
|---|---|
| `data` | A chunk of data is available |
| `end` | No more data is available |
| `error` | An error occurred |
| `close` | Underlying resource was closed |

### Readable Stream Modes

**Flowing Mode**

Data is delivered automatically through events such as `data`.

**Paused Mode**

Data is read when requested, commonly using `read()`.

Example:

```javascript
import { createReadStream } from "fs";

const readable = createReadStream("input.txt", {
  encoding: "utf-8"
});

readable.on("readable", () => {
  let chunk;

  while ((chunk = readable.read()) !== null) {
    console.log(chunk);
  }
});
```

---

## 3.2 Writable Streams

A writable stream is used to write data to a destination.

Examples:

- Writing files.
- Sending HTTP responses.
- Writing logs.
- Writing data to network connections.

### Example: Writing a File

```javascript
import { createWriteStream } from "fs";

const writable = createWriteStream("output.txt");

writable.write("Hello ");
writable.write("Node.js ");
writable.write("Streams");

writable.end();

writable.on("finish", () => {
  console.log("Writing completed");
});

writable.on("error", (error) => {
  console.error(error);
});
```

### Important Methods

| Method | Purpose |
|---|---|
| `write()` | Writes a chunk |
| `end()` | Signals that no more data will be written |
| `destroy()` | Destroys the stream |

### Important Events

- `drain`
- `finish`
- `error`
- `close`

The `finish` event indicates that all data has been processed by the writable stream after `end()`.

---

## 3.3 Duplex Streams

A duplex stream supports both reading and writing.

It has independent readable and writable sides.

Examples:

- TCP sockets.
- Network communication.
- Certain communication channels.

### Example: TCP Socket

```javascript
import net from "net";

const server = net.createServer((socket) => {
  socket.write("Welcome to the server");

  socket.on("data", (data) => {
    console.log("Client:", data.toString());

    socket.write("Message received");
  });
});

server.listen(4000, () => {
  console.log("TCP server running on port 4000");
});
```

Here:

- `socket.write()` sends data.
- `socket.on("data")` receives data.

Both operations are supported by the same socket.

---

## 3.4 Transform Streams

A transform stream is a special type of duplex stream that modifies data while passing it from input to output.

Examples:

- Compressing files.
- Decompressing files.
- Encrypting data.
- Changing text to uppercase.
- Processing CSV records.

### Example: Convert Text to Uppercase

```javascript
import { Transform } from "stream";

const upperCase = new Transform({
  transform(chunk, encoding, callback) {
    const result = chunk.toString().toUpperCase();

    callback(null, result);
  }
});

upperCase.on("data", (chunk) => {
  console.log(chunk.toString());
});

upperCase.write("hello ");
upperCase.write("node.js");
upperCase.end();
```

Output:

```text
HELLO
NODE.JS
```

### Transform Stream Structure

```text
Input Data
    |
    v
Transform Stream
    |
    v
Modify Data
    |
    v
Output Data
```

### Comparison of Stream Types

| Type | Read | Write | Example |
|---|---|---|---|
| Readable | Yes | No | File reader |
| Writable | No | Yes | File writer |
| Duplex | Yes | Yes | TCP socket |
| Transform | Yes | Yes | Compression |

---

# 4. Buffer in Node.js

## What Is a Buffer?

A Buffer is a Node.js object used to handle binary data directly.

JavaScript strings represent text, but files, images, audio, and network packets contain binary data.

Buffers allow Node.js to work with that data.

### Why Do We Need Buffers?

Examples:

- Reading images.
- Processing PDFs.
- Handling file uploads.
- Reading network packets.
- Encoding and decoding data.

### Create a Buffer

```javascript
const buffer = Buffer.from("Hello Node.js");

console.log(buffer);
```

### Create an Empty Buffer

```javascript
const buffer = Buffer.alloc(10);

console.log(buffer);
```

This creates a buffer of 10 bytes initialized to zero.

### Convert Buffer to String

```javascript
const buffer = Buffer.from("Hello");

console.log(buffer.toString());
```

Output:

```text
Hello
```

### Buffer Length

```javascript
const buffer = Buffer.from("Hello");

console.log(buffer.length);
```

Output:

```text
5
```

Buffer length represents bytes, not necessarily the number of characters.

### Buffer and UTF-8

```javascript
const buffer = Buffer.from("Hello");

console.log(buffer.toString("utf8"));
console.log(buffer.toString("hex"));
console.log(buffer.toString("base64"));
```

### Important Buffer Methods

| Method | Purpose |
|---|---|
| `Buffer.from()` | Creates a buffer from data |
| `Buffer.alloc()` | Creates a zero-filled buffer |
| `Buffer.allocUnsafe()` | Allocates uninitialized memory |
| `buffer.toString()` | Converts buffer to text |
| `buffer.length` | Returns byte length |
| `Buffer.concat()` | Combines buffers |
| `Buffer.isBuffer()` | Checks whether a value is a buffer |

**Security note:** `Buffer.allocUnsafe()` can expose previously allocated memory if used incorrectly. Use `Buffer.alloc()` when you need initialized memory.

---

# 5. Piping in Node.js

## What Is Piping?

Piping connects a readable stream to a writable stream.

Data flows automatically from the source to the destination.

### Without Pipe

```javascript
import { createReadStream, createWriteStream } from "fs";

const readable = createReadStream("input.txt");
const writable = createWriteStream("output.txt");

readable.on("data", (chunk) => {
  writable.write(chunk);
});

readable.on("end", () => {
  writable.end();
});
```

### With Pipe

```javascript
import { createReadStream, createWriteStream } from "fs";

const readable = createReadStream("input.txt");
const writable = createWriteStream("output.txt");

readable.pipe(writable);
```

Pipe handles the data flow and basic backpressure behavior.

### Pipe with Transform Stream

```javascript
import {
  createReadStream,
  createWriteStream
} from "fs";

import { Transform } from "stream";

const upperCase = new Transform({
  transform(chunk, encoding, callback) {
    callback(null, chunk.toString().toUpperCase());
  }
});

createReadStream("input.txt")
  .pipe(upperCase)
  .pipe(createWriteStream("output.txt"));
```

### Pipeline: Recommended for Stream Pipelines

For production stream pipelines, `pipeline()` is generally preferable because it forwards errors and cleans up streams.

```javascript
import {
  createReadStream,
  createWriteStream
} from "fs";

import { pipeline } from "stream/promises";

try {
  await pipeline(
    createReadStream("input.txt"),
    createWriteStream("output.txt")
  );

  console.log("File copied successfully");
} catch (error) {
  console.error("Pipeline failed:", error);
}
```

---

# 6. Backpressure

## What Is Backpressure?

Backpressure is a mechanism that prevents a fast data producer from overwhelming a slower data consumer.

Consider:

```text
Readable Stream: Produces 100 MB/sec
Writable Stream: Processes 10 MB/sec
```

The producer generates data faster than the destination can consume it.

Without flow control, buffered data can grow and consume excessive memory.

Backpressure helps control this problem.

### How Backpressure Works

When a writable stream's internal buffer reaches its high-water mark, `write()` returns `false`.

The producer should pause until the writable stream emits `drain`.

### Example Without Backpressure Handling

```javascript
import { createReadStream, createWriteStream } from "fs";

const readable = createReadStream("large.txt");
const writable = createWriteStream("output.txt");

readable.on("data", (chunk) => {
  writable.write(chunk);
});

readable.on("end", () => {
  writable.end();
});
```

This code ignores the return value of `write()`, so it may buffer too much data.

### Example With Backpressure Handling

```javascript
import { createReadStream, createWriteStream } from "fs";

const readable = createReadStream("large.txt");
const writable = createWriteStream("output.txt");

readable.on("data", (chunk) => {
  const canContinue = writable.write(chunk);

  if (!canContinue) {
    readable.pause();
  }
});

writable.on("drain", () => {
  readable.resume();
});

readable.on("error", (error) => {
  console.error(error);
});

writable.on("error", (error) => {
  console.error(error);
});

readable.on("end", () => {
  writable.end();
});
```

### Important Terms

| Term | Meaning |
|---|---|
| `highWaterMark` | Threshold for the stream's internal buffer |
| `write()` | Returns whether writing can continue immediately |
| `drain` | Signals that the writable buffer can accept more data |
| `pause()` | Pauses readable data flow |
| `resume()` | Resumes readable data flow |

### Important

Using `pipe()` or `pipeline()` is usually simpler and safer than manually implementing backpressure.

---

# 7. EventEmitter

## What Is EventEmitter?

EventEmitter is a Node.js class used to implement event-driven communication.

One part of an application emits an event, and other parts listen for that event.

It is useful when different components need to communicate without directly depending on each other.

### Import EventEmitter

```javascript
import EventEmitter from "events";

const emitter = new EventEmitter();
```

### Emit an Event

```javascript
emitter.emit("message", "Hello Node.js");
```

### Listen for an Event

```javascript
emitter.on("message", (data) => {
  console.log(data);
});
```

### Complete Example

```javascript
import EventEmitter from "events";

const emitter = new EventEmitter();

emitter.on("userRegistered", (user) => {
  console.log("New user:", user.name);
});

emitter.emit("userRegistered", {
  name: "Rahul",
  email: "rahul@gmail.com"
});
```

### Important EventEmitter Methods

| Method | Purpose |
|---|---|
| `on()` | Registers a listener |
| `once()` | Registers a one-time listener |
| `emit()` | Triggers an event |
| `off()` | Removes a listener |
| `removeListener()` | Removes a listener |
| `removeAllListeners()` | Removes all listeners |
| `listenerCount()` | Counts listeners |

### once() Example

```javascript
emitter.once("login", () => {
  console.log("Login event happened");
});

emitter.emit("login");
emitter.emit("login");
```

The callback runs only once.

### Special Error Event

An EventEmitter that emits an `error` event without a registered error listener can cause the process to throw.

```javascript
emitter.on("error", (error) => {
  console.error("Event error:", error);
});

emitter.emit("error", new Error("Something went wrong"));
```

### Real-World Use Cases

- User registration events.
- Notification systems.
- Logging.
- Payment events.
- Real-time applications.
- Internal application communication.

**Important:** EventEmitter is an in-process communication mechanism. It is not a distributed message queue like RabbitMQ or Kafka.

---

# 8. Worker Threads

## What Are Worker Threads?

Worker Threads allow Node.js to execute JavaScript in multiple threads.

They are especially useful for CPU-intensive tasks.

Examples:

- Image processing.
- Large calculations.
- Data processing.
- Complex mathematical operations.
- CPU-intensive encryption or compression workloads.

### Why Do We Need Worker Threads?

JavaScript running on the main thread can block the event loop when it performs long CPU-intensive operations.

Example:

```javascript
function heavyCalculation() {
  let result = 0;

  for (let i = 0; i < 1_000_000_000; i++) {
    result += i;
  }

  return result;
}

console.log(heavyCalculation());
```

This blocks the main JavaScript thread while the loop runs.

Worker Threads allow the calculation to execute in a separate thread.

### Create Worker File

`worker.js`

```javascript
import { parentPort } from "worker_threads";

let result = 0;

for (let i = 0; i < 1_000_000_000; i++) {
  result += i;
}

parentPort.postMessage(result);
```

### Main File

`server.js`

```javascript
import { Worker } from "worker_threads";

const worker = new Worker(
  new URL("./worker.js", import.meta.url)
);

worker.on("message", (result) => {
  console.log("Result:", result);
});

worker.on("error", (error) => {
  console.error("Worker error:", error);
});

worker.on("exit", (code) => {
  console.log("Worker exited:", code);
});
```

### How Worker Threads Communicate

```text
Main Thread
    |
    | Create Worker
    v
Worker Thread
    |
    | Perform CPU Task
    v
Result
    |
    | postMessage()
    v
Main Thread
```

### Important Worker Thread Features

- Separate JavaScript execution threads.
- Message-based communication.
- Optional shared memory through SharedArrayBuffer.
- Useful for CPU-intensive operations.
- Can run JavaScript modules independently.

### Worker Threads vs Main Thread

| Main Thread | Worker Thread |
|---|---|
| Handles normal application execution | Executes separate worker tasks |
| Runs the main event loop | Has its own JavaScript execution context |
| CPU-heavy work can block it | Can execute CPU-heavy work separately |
| Coordinates application operations | Communicates using messages or shared memory |

**Important:** Creating a new worker for every small task is inefficient. For repeated workloads, consider a worker pool.

---

# 9. Child Processes

## What Is a Child Process?

A child process is a separate operating-system process created by a Node.js application.

Node.js provides the `child_process` module to execute external commands and programs.

### Why Do We Need Child Processes?

Examples:

- Running Python scripts.
- Executing shell commands.
- Running Git commands.
- Performing external image processing.
- Running separate backend services.
- Executing independent programs.

### Important Child Process Methods

| Method | Purpose |
|---|---|
| `spawn()` | Starts a process and streams its output |
| `exec()` | Executes a command through a shell and buffers output |
| `execFile()` | Executes a specified executable directly |
| `fork()` | Starts another Node.js process with IPC support |

### 9.1 spawn()

Useful for commands that produce large or continuous output.

```javascript
import { spawn } from "child_process";

const child = spawn("node", ["--version"]);

child.stdout.on("data", (data) => {
  console.log("Output:", data.toString());
});

child.stderr.on("data", (data) => {
  console.error("Error:", data.toString());
});

child.on("close", (code) => {
  console.log("Process exited:", code);
});
```

### 9.2 exec()

Useful for commands with relatively small output.

```javascript
import { exec } from "child_process";

exec("node --version", (error, stdout, stderr) => {
  if (error) {
    console.error(error);
    return;
  }

  console.log(stdout);
});
```

`exec()` uses a shell and buffers the output. Avoid inserting untrusted user input into shell command strings because that can create command-injection vulnerabilities.

### 9.3 execFile()

Runs an executable without using a shell by default.

```javascript
import { execFile } from "child_process";

execFile(
  "node",
  ["--version"],
  (error, stdout, stderr) => {
    if (error) {
      console.error(error);
      return;
    }

    console.log(stdout);
  }
);
```

### 9.4 fork()

Creates a new Node.js process and establishes an IPC communication channel.

`parent.js`

```javascript
import { fork } from "child_process";

const child = fork("./child.js");

child.send({
  message: "Hello child process"
});

child.on("message", (data) => {
  console.log("From child:", data);
});
```

`child.js`

```javascript
process.on("message", (data) => {
  console.log("From parent:", data);

  process.send({
    message: "Hello parent process"
  });
});
```

### Worker Threads vs Child Processes

| Worker Threads | Child Processes |
|---|---|
| Separate threads | Separate processes |
| Share the same process | Have separate process memory |
| Lower overhead for many CPU tasks | Generally higher process overhead |
| Can use shared memory | Communicate through IPC or other channels |
| Good for parallel JavaScript computation | Good for executing independent programs |

---

# 10. Clustering in Node.js

## What Is Clustering?

Clustering allows Node.js applications to create multiple worker processes that can share a server port.

This helps utilize multiple CPU cores for handling application requests.

### Why Do We Need Clustering?

A single Node.js process generally executes JavaScript on one main thread.

A server running on a multi-core machine may benefit from multiple Node.js processes.

### Architecture

```text
                Master Process
                      |
          ┌───────────┼───────────┐
          |           |           |
          v           v           v
       Worker 1    Worker 2    Worker 3
          |           |           |
          v           v           v
       Request     Request     Request
```

### Example Using Cluster

`server.js`

```javascript
import cluster from "node:cluster";
import os from "node:os";
import express from "express";

if (cluster.isPrimary) {
  const cpuCount = os.availableParallelism();

  console.log(`Primary process: ${process.pid}`);

  for (let i = 0; i < cpuCount; i++) {
    cluster.fork();
  }

  cluster.on("exit", (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} exited`);

    // Example restart policy; production systems
    // should use a restart limit and backoff.
    cluster.fork();
  });
} else {
  const app = express();

  app.get("/", (req, res) => {
    res.json({
      message: "Hello from worker",
      processId: process.pid
    });
  });

  app.listen(5000, () => {
    console.log(`Worker ${process.pid} started`);
  });
}
```

Run:

```bash
node server.js
```

### Important Clustering Concepts

- Primary process manages workers.
- Worker processes handle requests.
- Workers share the server port through cluster support.
- Each worker has separate memory.
- Workers can be restarted if they crash.

### Important Production Considerations

- Do not create unlimited workers.
- Monitor worker crashes.
- Use restart backoff to avoid crash loops.
- Use external storage for sessions and shared application state.
- Ensure scheduled jobs do not accidentally run once per worker.
- Consider process managers or container orchestration for production.

---

# 11. Multithreading Concepts

## What Is a Thread?

A thread is an execution unit within a process.

A process can contain one or more threads.

### Single-Threaded Execution

A single JavaScript thread executes one task at a time.

```text
Task A
  |
  v
Task B
  |
  v
Task C
```

### Multithreaded Execution

Multiple threads can execute tasks concurrently.

```text
Thread 1: Task A
Thread 2: Task B
Thread 3: Task C
```

On multiple CPU cores, threads may execute in parallel.

### Concurrency vs Parallelism

**Concurrency**

Multiple tasks make progress over overlapping periods.

**Parallelism**

Multiple tasks execute at the same time on different execution resources.

| Concurrency | Parallelism |
|---|---|
| Managing multiple tasks | Executing multiple tasks simultaneously |
| Tasks may take turns | Tasks run at the same time |
| Can happen on one thread | Requires multiple execution resources |

### How Node.js Handles Asynchronous Work

Node.js combines:

- JavaScript execution on the main thread.
- Event loop.
- Operating-system asynchronous I/O.
- libuv thread pool for certain operations.
- Worker Threads for parallel JavaScript execution.
- Child Processes for separate processes.

**Important:** Node.js is not simply single-threaded internally. The main JavaScript execution thread is generally single-threaded, but the runtime uses other execution resources.

---

# 12. Memory Management

## What Is Memory Management?

Memory management is the process of allocating, using, and releasing memory during application execution.

Node.js applications use memory for:

- Objects.
- Arrays.
- Strings.
- Buffers.
- Function execution.
- Database results.
- Cached data.
- Active requests.

### Memory Areas

At a high level, V8 manages:

**1. Heap Memory**

Stores JavaScript objects and dynamically allocated data.

**2. Stack Memory**

Stores function execution frames and local execution information.

**3. External Memory**

Includes memory associated with native resources and data such as Buffers.

### Example of Memory Usage

```javascript
const users = [];

for (let i = 0; i < 100000; i++) {
  users.push({
    id: i,
    name: `User ${i}`
  });
}
```

The array retains references to all created objects.

These objects cannot be garbage-collected while they remain reachable.

### Check Memory Usage

```javascript
console.log(process.memoryUsage());
```

Example output fields:

```javascript
{
  rss: 0,
  heapTotal: 0,
  heapUsed: 0,
  external: 0,
  arrayBuffers: 0
}
```

### Important Memory Metrics

| Metric | Meaning |
|---|---|
| `rss` | Total resident memory used by the process |
| `heapTotal` | Total V8 heap allocated |
| `heapUsed` | Heap currently used |
| `external` | Memory associated with native objects |
| `arrayBuffers` | Memory used by ArrayBuffers and related data |

The values above are placeholders; actual values depend on runtime usage.

---

# 13. Garbage Collection

## What Is Garbage Collection?

Garbage Collection (GC) is the automatic process of identifying and reclaiming memory that is no longer reachable by the application.

Node.js uses the V8 engine, which includes a garbage collector.

### Why Is Garbage Collection Needed?

Consider:

```javascript
let user = {
  name: "Rahul"
};

user = null;
```

The original object is no longer reachable through `user`.

It becomes eligible for garbage collection if no other references exist.

### How Garbage Collection Works

At a simplified level:

1. V8 identifies objects reachable from roots.
2. Objects that are no longer reachable can be reclaimed.
3. Memory can then be reused.

### Common Garbage Collection Concepts

**1. Marking**

Identifies objects that are reachable.

**2. Sweeping**

Reclaims memory occupied by unreachable objects.

**3. Compaction**

Moves live objects to reduce memory fragmentation.

**4. Generational Collection**

V8 separates objects based on their lifetime characteristics.

Young-generation objects are typically collected more frequently than long-lived objects.

### Memory Leak

A memory leak occurs when an application retains references to objects that it no longer needs.

Example:

```javascript
const cache = [];

setInterval(() => {
  cache.push({
    data: new Array(100000).fill("Node.js")
  });
}, 1000);
```

This continuously adds objects to an array that is never cleared.

Memory usage can grow over time.

### Common Causes of Memory Leaks

- Unbounded caches.
- Unremoved event listeners.
- Forgotten timers.
- Global variables holding large objects.
- Unreleased resources.
- Closures retaining unnecessary references.
- Accumulating request data.

### How to Prevent Memory Leaks

- Remove unused event listeners.
- Clear timers when they are no longer needed.
- Set cache size limits.
- Release file and network resources.
- Avoid retaining unnecessary references.
- Monitor memory usage over time.

---

# 14. Performance Optimization

## What Is Performance Optimization?

Performance optimization improves the speed, efficiency, responsiveness, and resource usage of an application.

### Common Optimization Techniques

### 1. Use Asynchronous Operations

Avoid blocking the main thread with unnecessary synchronous I/O.

Bad for normal server workloads:

```javascript
import fs from "fs";

const data = fs.readFileSync("large.txt", "utf-8");
```

Better:

```javascript
import { readFile } from "fs/promises";

const data = await readFile("large.txt", "utf-8");
```

### 2. Use Streams for Large Files

Avoid loading huge files entirely into memory.

```javascript
import { createReadStream } from "fs";

const stream = createReadStream("large.txt");

stream.pipe(process.stdout);
```

### 3. Optimize Database Queries

- Use appropriate indexes.
- Select only required fields.
- Avoid unnecessary database requests.
- Use pagination.
- Avoid N+1 query patterns.
- Analyze slow queries.

### 4. Use Caching

Caching stores frequently accessed data for faster retrieval.

Example:

```javascript
const cache = new Map();

function getUser(id) {
  if (cache.has(id)) {
    return cache.get(id);
  }

  const user = {
    id,
    name: "Rahul"
  };

  cache.set(id, user);

  return user;
}
```

This is only a basic in-memory example. Production caches need expiration, size limits, invalidation strategies, and possibly Redis for shared storage.

### 5. Use Compression

```bash
npm install compression
```

```javascript
import compression from "compression";

app.use(compression());
```

Compression can reduce HTTP response size, but its CPU cost should be considered.

### 6. Avoid Blocking the Event Loop

Move expensive CPU-intensive operations to Worker Threads or another suitable execution system.

### 7. Use Connection Pooling

Reuse database connections instead of repeatedly opening new connections.

### 8. Optimize Dependencies

- Remove unused packages.
- Keep dependencies updated.
- Avoid unnecessary middleware.
- Check package size and runtime overhead.

### 9. Use Pagination

Do not return thousands of records when the client only needs a small page.

### 10. Monitor Application Performance

Track:

- API response time.
- CPU usage.
- Memory usage.
- Database query time.
- Error rates.
- Event loop delay.
- Throughput.

---

# 15. Profiling in Node.js

## What Is Profiling?

Profiling is the process of measuring application behavior to identify performance problems.

It helps answer questions such as:

- Which function consumes the most CPU?
- Why is memory usage increasing?
- Which API endpoint is slow?
- Is the event loop blocked?
- Which operation creates excessive allocations?

### Why Is Profiling Important?

Without profiling, developers often optimize code based on assumptions.

Profiling helps identify actual bottlenecks.

### 15.1 CPU Profiling

CPU profiling identifies functions that consume significant processor time.

Run:

```bash
node --cpu-prof server.js
```

Node.js generates a CPU profile that can be inspected using Chrome DevTools.

### 15.2 Heap Profiling

Heap snapshots help inspect objects retained in memory.

Run:

```bash
node --inspect server.js
```

Then:

1. Open Chrome.
2. Navigate to `chrome://inspect`.
3. Find the Node.js process.
4. Open DevTools.
5. Select the Memory tab.
6. Take a heap snapshot.

Use snapshots to investigate retained objects and potential memory leaks.

### 15.3 Performance Measurement

Node.js provides the `perf_hooks` module.

```javascript
import { performance } from "perf_hooks";

const start = performance.now();

let result = 0;

for (let i = 0; i < 1000000; i++) {
  result += i;
}

const end = performance.now();

console.log(`Execution time: ${end - start} ms`);
```

### 15.4 Performance API

```javascript
import { performance, PerformanceObserver } from "perf_hooks";

const observer = new PerformanceObserver((items) => {
  for (const entry of items.getEntries()) {
    console.log(entry.name, entry.duration);
  }
});

observer.observe({
  entryTypes: ["measure"]
});

performance.mark("start");

// Code to measure
await new Promise((resolve) => setTimeout(resolve, 100));

performance.mark("end");

performance.measure("my-operation", "start", "end");
```

### 15.5 Event Loop Delay Monitoring

A blocked event loop can make an API slow even when database operations are fast.

```javascript
import { monitorEventLoopDelay } from "perf_hooks";

const histogram = monitorEventLoopDelay({
  resolution: 20
});

histogram.enable();

setInterval(() => {
  console.log({
    meanDelayMs: histogram.mean / 1e6,
    maxDelayMs: histogram.max / 1e6
  });

  histogram.reset();
}, 5000);
```

### Useful Profiling Tools

| Tool | Purpose |
|---|---|
| Chrome DevTools | Inspect CPU and memory |
| `node --cpu-prof` | Generate CPU profiles |
| `node --inspect` | Debug and profile Node.js |
| `perf_hooks` | Measure execution performance |
| Clinic.js | Diagnose Node.js performance |
| 0x | Visualize CPU profiles |
| `process.memoryUsage()` | Monitor memory metrics |

---

# 16. Important Comparison: Worker Threads vs Child Processes vs Cluster

These concepts are related but solve different problems.

| Feature | Worker Threads | Child Processes | Cluster |
|---|---|---|---|
| Execution | Separate threads | Separate processes | Multiple worker processes |
| Main purpose | CPU-intensive JavaScript | Run separate programs/processes | Scale server across CPU cores |
| Memory | Same process, separate execution contexts | Separate process memory | Separate process memory |
| Communication | Messages/shared memory | IPC, pipes, etc. | Worker communication/IPC |
| Typical use | Image processing, calculations | Python scripts, shell commands | Multi-process HTTP servers |

### Which Should You Use?

- Use Worker Threads for CPU-intensive JavaScript tasks.
- Use Child Processes to execute external programs or isolate processes.
- Use Cluster when scaling a Node.js server using multiple worker processes.

---

# 17. Practical Mini Projects

## Project 1: Large File Processing System

Features:

- Read a large file using streams.
- Process chunks.
- Convert text to uppercase.
- Write the result into another file.
- Handle stream errors.
- Use `pipeline()`.

## Project 2: Image Processing Worker

Features:

- Accept an image upload.
- Send processing work to a Worker Thread.
- Process the image outside the main JavaScript thread.
- Return the result.
- Measure execution time.

## Project 3: Background Task Runner

Features:

- Execute a Python script using `spawn()`.
- Receive output from the child process.
- Handle errors.
- Track process completion.

## Project 4: Multi-Core Express Server

Features:

- Use Cluster.
- Create multiple workers.
- Display process ID in API responses.
- Handle worker failures.
- Monitor memory usage.

## Project 5: Memory Monitoring System

Features:

- Monitor RSS and heap usage.
- Record memory metrics periodically.
- Detect sustained memory growth.
- Generate performance reports.

---

# 18. Important Interview Questions

## Beginner Level

**1. What are streams in Node.js?**

Streams process data in smaller chunks instead of loading the entire dataset into memory.

**2. What are the four types of streams?**

Readable, Writable, Duplex, and Transform.

**3. What is a Buffer?**

A Buffer is a Node.js object used to handle binary data.

**4. What is piping?**

Piping connects a readable stream to a writable stream.

**5. What is backpressure?**

Backpressure prevents a fast producer from overwhelming a slower consumer.

**6. What is EventEmitter?**

EventEmitter provides an event-based communication mechanism.

## Intermediate Level

**7. What are Worker Threads?**

Worker Threads allow JavaScript to execute in separate threads.

**8. What are Child Processes?**

Child Processes allow Node.js to execute separate operating-system processes.

**9. What is clustering?**

Clustering allows multiple Node.js worker processes to share a server port.

**10. What is garbage collection?**

Garbage collection automatically reclaims memory occupied by unreachable objects.

**11. What is a memory leak?**

A memory leak occurs when unnecessary objects remain reachable and consume memory.

**12. What is the difference between concurrency and parallelism?**

Concurrency is managing overlapping tasks; parallelism is executing tasks simultaneously.

## Advanced Level

**13. Why are streams useful for large files?**

They reduce memory consumption by processing data in chunks.

**14. What does `write()` returning false mean?**

The writable stream has reached its buffering threshold, and the producer should wait for `drain` before continuing.

**15. What is the difference between `pipe()` and `pipeline()`?**

`pipe()` connects streams. `pipeline()` also provides coordinated error propagation and cleanup.

**16. Why should CPU-intensive work not run on the main thread?**

It can block the event loop and delay other requests.

**17. What is the difference between Worker Threads and Child Processes?**

Worker Threads execute JavaScript in separate threads within the same process, while Child Processes execute in separate processes.

**18. Why is clustering useful?**

It allows an application to use multiple processes across CPU cores to handle more requests.

**19. What is V8 garbage collection?**

It is the process used by V8 to reclaim memory occupied by unreachable JavaScript objects.

**20. What is profiling?**

Profiling measures application performance to identify CPU, memory, and execution bottlenecks.

**21. What is the event loop?**

The event loop coordinates asynchronous callbacks and other scheduled work in Node.js.

**22. What is the difference between heap and stack memory?**

The heap stores dynamically allocated objects, while the stack manages function execution frames and related execution state.

**23. What is `process.memoryUsage()`?**

It returns memory usage statistics for the current Node.js process.

**24. What is the purpose of `perf_hooks`?**

It provides APIs for measuring performance and monitoring runtime behavior.

**25. How do you identify a memory leak?**

Monitor memory over time, reproduce the workload, compare heap snapshots, and identify objects that remain unnecessarily reachable.

---

# 19. Practical Assignments

## Beginner

- [ ] Read a file using `createReadStream()`.
- [ ] Write a file using `createWriteStream()`.
- [ ] Create a Transform stream.
- [ ] Copy a large file using `pipe()`.
- [ ] Copy a file using `pipeline()`.
- [ ] Create and manipulate Buffers.
- [ ] Implement a custom EventEmitter.
- [ ] Listen for stream errors.

## Intermediate

- [ ] Implement manual backpressure handling.
- [ ] Build a TCP server using Duplex streams.
- [ ] Create a Worker Thread.
- [ ] Execute a Python script using `spawn()`.
- [ ] Execute a Node.js child process using `fork()`.
- [ ] Create an Express server using Cluster.
- [ ] Monitor application memory.
- [ ] Create a basic performance measurement system.

## Advanced

- [ ] Build a worker pool for CPU-intensive tasks.
- [ ] Process large CSV files using streams.
- [ ] Build a file compression pipeline using Transform streams.
- [ ] Create a background job execution system.
- [ ] Detect and fix a simulated memory leak.
- [ ] Generate and inspect CPU profiles.
- [ ] Compare single-process and multi-process server performance.
- [ ] Monitor event loop delay under load.

---

# 20. Quick Revision Cheat Sheet

### Streams

```javascript
createReadStream()
createWriteStream()

readable.on("data", callback)
readable.on("end", callback)

writable.write(data)
writable.end()

readable.pipe(writable)
pipeline(readable, writable)
```

### Buffer

```javascript
Buffer.from("Hello")
Buffer.alloc(10)
Buffer.concat([buffer1, buffer2])
buffer.toString()
buffer.length
```

### EventEmitter

```javascript
import EventEmitter from "events";

const emitter = new EventEmitter();

emitter.on("event", callback);
emitter.once("event", callback);
emitter.emit("event", data);
emitter.off("event", callback);
```

### Worker Threads

```javascript
import { Worker } from "worker_threads";

const worker = new Worker(
  new URL("./worker.js", import.meta.url)
);

worker.on("message", callback);
worker.on("error", callback);
worker.on("exit", callback);
```

### Child Processes

```javascript
import {
  spawn,
  exec,
  execFile,
  fork
} from "child_process";
```

### Cluster

```javascript
import cluster from "node:cluster";
import os from "node:os";

cluster.isPrimary;
cluster.fork();
os.availableParallelism();
```

### Memory Management

```javascript
process.memoryUsage();
process.memoryUsage().heapUsed;
process.memoryUsage().rss;
```

### Profiling

```bash
node --inspect server.js

node --cpu-prof server.js
```

### Performance Hooks

```javascript
import { performance } from "perf_hooks";

const start = performance.now();

// Code to measure

const end = performance.now();

console.log(end - start);
```

---

# 21. Module 11 Completion Checklist

Before moving to the next module, make sure you can:

- [ ] Explain streams and their benefits.
- [ ] Implement Readable streams.
- [ ] Implement Writable streams.
- [ ] Understand Duplex streams.
- [ ] Create Transform streams.
- [ ] Understand Buffers and binary data.
- [ ] Connect streams using piping.
- [ ] Explain and handle backpressure.
- [ ] Implement EventEmitter.
- [ ] Create and communicate with Worker Threads.
- [ ] Execute Child Processes.
- [ ] Understand Node.js clustering.
- [ ] Explain concurrency and parallelism.
- [ ] Understand memory management.
- [ ] Explain garbage collection.
- [ ] Identify common memory leaks.
- [ ] Optimize Node.js application performance.
- [ ] Profile CPU and memory usage.

## Final Practical Goal

Build an advanced Node.js processing system that can:

1. Accept large file uploads.
2. Process files using streams.
3. Transform and compress data.
4. Handle backpressure.
5. Move CPU-intensive tasks into Worker Threads.
6. Execute external programs using Child Processes.
7. Scale an Express server using Cluster.
8. Monitor memory and CPU usage.
9. Identify performance bottlenecks through profiling.

**Core takeaway:** Streams help process large data efficiently, Worker Threads help execute CPU-intensive JavaScript in parallel, Child Processes run separate programs, Cluster scales Node.js across processes, and profiling helps identify performance problems.