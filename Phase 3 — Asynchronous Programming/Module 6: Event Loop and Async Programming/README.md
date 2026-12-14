# Module 6: Event Loop and Asynchronous Programming in Node.js

## 1. Introduction to Asynchronous Programming

JavaScript is traditionally single-threaded when executing application code on its main thread. This means it executes one piece of JavaScript code at a time on that thread.

However, backend applications need to perform many operations, such as:

- Reading files.
- Connecting to databases.
- Sending HTTP requests.
- Processing API requests.
- Running timers.
- Communicating with external services.

If JavaScript waited for every operation to finish before doing anything else, applications would become slow and unresponsive.

This is where **asynchronous programming** becomes important.

### What is Synchronous Programming?

Synchronous programming means operations execute sequentially. The next operation waits until the current operation finishes.

Example:

```js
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

Each statement executes in order.

### What is Asynchronous Programming?

Asynchronous programming allows certain operations to start and complete later without blocking the JavaScript thread while they are waiting.

Example:

```js
console.log("First");

setTimeout(() => {
  console.log("Second");
}, 2000);

console.log("Third");
```

Output:

```text
First
Third
Second
```

**Explanation:**

1. First is printed.
2. `setTimeout()` schedules a callback.
3. JavaScript continues executing the next statement.
4. Third is printed.
5. After the timer becomes eligible to run, its callback executes when the event loop can process it.

The important point is that JavaScript does not sit idle for two seconds.

---

## 2. Synchronous vs Asynchronous Programming

| Synchronous | Asynchronous |
|---|---|
| Executes operations sequentially | Allows operations to complete later |
| Next operation waits | Main thread can continue |
| Easier to understand initially | Requires understanding callbacks, Promises, etc. |
| Can block execution | Can avoid blocking during I/O |
| Suitable for simple sequential tasks | Useful for I/O-heavy applications |

### Practical Example

**Synchronous file reading:**

```js
import fs from "node:fs";

console.log("Start");

const data = fs.readFileSync("hello.txt", "utf-8");

console.log(data);

console.log("End");
```

Execution:

```text
Start
File content
End
```

The main JavaScript thread waits until the file operation finishes.

**Asynchronous file reading:**

```js
import fs from "node:fs";

console.log("Start");

fs.readFile("hello.txt", "utf-8", (err, data) => {
  if (err) {
    console.log(err);
    return;
  }

  console.log(data);
});

console.log("End");
```

Possible output:

```text
Start
End
File content
```

The file operation is performed asynchronously, and its callback runs when the result is ready.

**Important:** Asynchronous does not automatically mean parallel execution. It means the program does not have to block while waiting for an operation.

---

## 3. Blocking vs Non-Blocking Code

These concepts are closely related to synchronous and asynchronous programming.

### What is Blocking Code?

Blocking code prevents the JavaScript thread from continuing until an operation finishes.

Example:

```js
import fs from "node:fs";

console.log("Start");

const data = fs.readFileSync("hello.txt", "utf-8");

console.log(data);

console.log("End");
```

While `readFileSync()` is running, JavaScript cannot execute other application code on that thread.

### What is Non-Blocking Code?

Non-blocking code allows JavaScript to continue executing while an asynchronous operation is pending.

Example:

```js
import fs from "node:fs";

console.log("Start");

fs.readFile("hello.txt", "utf-8", (err, data) => {
  if (err) {
    console.log(err);
    return;
  }

  console.log(data);
});

console.log("End");
```

JavaScript continues executing without waiting for the file-reading operation.

### Real-World Backend Example

Imagine 100 users send requests to your Node.js server.

If the server performs a blocking file operation for every request, other requests may have to wait while the JavaScript thread is blocked.

With asynchronous I/O, Node.js can continue handling other work while an I/O operation is pending.

| Blocking | Non-Blocking |
|---|---|
| Stops JavaScript execution temporarily | Allows JavaScript to continue |
| Can delay other requests | Better suited to concurrent I/O |
| Example: `readFileSync()` | Example: `readFile()` |

---

## 4. Understanding Callbacks

A callback is a function passed as an argument to another function so that it can be executed later or at a particular point in the operation.

Callbacks are commonly used in Node.js asynchronous programming.

### Basic Example

```js
function greet(name, callback) {
  console.log(`Hello ${name}`);

  callback();
}

function sayWelcome() {
  console.log("Welcome to Node.js");
}

greet("Madhu", sayWelcome);
```

Output:

```text
Hello Madhu
Welcome to Node.js
```

Here:

- `sayWelcome` is a callback function.
- It is passed to `greet()`.
- `greet()` executes the callback.

### Asynchronous Callback Example

```js
console.log("Start");

setTimeout(() => {
  console.log("Callback executed");
}, 2000);

console.log("End");
```

Output:

```text
Start
End
Callback executed
```

The callback executes after the timer becomes eligible and the event loop can process it.

### Node.js Error-First Callback Pattern

Many Node.js callback APIs follow an error-first callback pattern.

Example:

```js
import fs from "node:fs";

fs.readFile("hello.txt", "utf-8", (err, data) => {
  if (err) {
    console.log("Error:", err.message);
    return;
  }

  console.log(data);
});
```

The first argument represents an error, and the second argument contains the result.

**Interview point:** Always handle the error before using the returned data.

---

## 5. Callback Hell

Callback hell occurs when multiple nested callbacks make code difficult to read, understand, debug, and maintain.

It is also called the Pyramid of Doom.

### Example of Callback Hell

Imagine a backend application that needs to:

1. Read a user.
2. Get the user's orders.
3. Get the order details.
4. Generate an invoice.

Using nested callbacks:

```js
getUser(userId, (err, user) => {
  if (err) return console.log(err);

  getOrders(user.id, (err, orders) => {
    if (err) return console.log(err);

    getOrderDetails(orders[0].id, (err, details) => {
      if (err) return console.log(err);

      generateInvoice(details, (err, invoice) => {
        if (err) return console.log(err);

        console.log(invoice);
      });
    });
  });
});
```

### Problems with Callback Hell

- Difficult to read.
- Difficult to maintain.
- Error handling becomes repetitive.
- Deep nesting makes debugging harder.
- Complex workflows become difficult to manage.

### Solution

Modern JavaScript provides:

- Promises.
- Promise chaining.
- Async/await.

These make asynchronous code easier to organize.

---

## 6. Understanding Promises

A Promise is a JavaScript object representing the eventual completion or failure of an asynchronous operation.

A Promise has three states:

| State | Meaning |
|---|---|
| Pending | Operation is still in progress |
| Fulfilled | Operation completed successfully |
| Rejected | Operation failed |

A settled Promise is either fulfilled or rejected. Once settled, its state does not change.

### Promise Syntax

```js
const promise = new Promise((resolve, reject) => {
  // Asynchronous operation

  if (true) {
    resolve("Operation successful");
  } else {
    reject("Operation failed");
  }
});
```

### Understanding resolve() and reject()

- `resolve()` fulfills the Promise with a value.
- `reject()` rejects the Promise with a reason.

### Example

```js
const myPromise = new Promise((resolve, reject) => {
  const success = true;

  if (success) {
    resolve("Data received successfully");
  } else {
    reject(new Error("Something went wrong"));
  }
});

myPromise
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.log(error.message);
  });
```

Output:

```text
Data received successfully
```

### Using setTimeout() with Promises

```js
function getData() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("Data fetched");
    }, 2000);
  });
}

getData().then((data) => {
  console.log(data);
});
```

The Promise is fulfilled after the timer callback executes.

---

## 7. Promise Chaining

Promise chaining means connecting multiple `.then()` methods so that asynchronous operations can execute in sequence.

The value returned by one `.then()` becomes the input for the next `.then()`.

### Example

```js
Promise.resolve(10)
  .then((number) => {
    console.log(number);

    return number * 2;
  })
  .then((result) => {
    console.log(result);

    return result + 5;
  })
  .then((finalResult) => {
    console.log(finalResult);
  });
```

Output:

```text
10
20
25
```

### How Promise Chaining Works

1. First `.then()` receives 10.
2. It returns 20.
3. Second `.then()` receives 20.
4. It returns 25.
5. Third `.then()` receives 25.

### Error Handling in Promise Chains

```js
Promise.resolve("Start")
  .then((value) => {
    console.log(value);

    throw new Error("Something failed");
  })
  .then((value) => {
    console.log(value);
  })
  .catch((error) => {
    console.log(error.message);
  });
```

Output:

```text
Start
Something failed
```

When a Promise is rejected or an error is thrown inside a `.then()`, control moves to the next applicable rejection handler, usually `.catch()`.

### Promise.finally()

`finally()` executes whether the Promise fulfills or rejects.

```js
fetchData()
  .then((data) => {
    console.log(data);
  })
  .catch((error) => {
    console.log(error);
  })
  .finally(() => {
    console.log("Operation completed");
  });
```

Use cases:

- Hiding loading indicators.
- Closing resources.
- Cleaning up temporary state.

---

## 8. Async/Await

Async/await is modern JavaScript syntax for working with Promises.

It makes asynchronous code look similar to synchronous code.

### async Keyword

The `async` keyword makes a function return a Promise.

Example:

```js
async function greet() {
  return "Hello Node.js";
}

greet().then((result) => {
  console.log(result);
});
```

Even though the function returns a normal string, JavaScript wraps it in a fulfilled Promise.

### await Keyword

The `await` keyword pauses execution of the surrounding async function until the awaited Promise settles.

Example:

```js
function getData() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("Data received");
    }, 2000);
  });
}

async function main() {
  console.log("Start");

  const result = await getData();

  console.log(result);

  console.log("End");
}

main();
```

Output:

```text
Start
Data received
End
```

The surrounding async function waits for the Promise, but the JavaScript thread is not blocked.

### Error Handling with try/catch

```js
async function fetchData() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const data = await response.json();

    console.log(data);
  } catch (error) {
    console.log("Error:", error.message);
  }
}

fetchData();
```

### Sequential vs Parallel Async Operations

**Sequential execution:**

```js
async function main() {
  const user = await getUser();
  const orders = await getOrders();

  console.log(user, orders);
}
```

The second operation starts only after the first finishes.

**Parallel execution:**

```js
async function main() {
  const [user, orders] = await Promise.all([
    getUser(),
    getOrders()
  ]);

  console.log(user, orders);
}
```

Both operations are started without waiting for one another. `Promise.all()` fulfills when all input Promises fulfill, and rejects if one rejects.

Use parallel execution when operations are independent.

### Important Promise Utility Methods

| Method | Purpose |
|---|---|
| `Promise.all()` | Fulfills when all fulfill; rejects on the first rejection |
| `Promise.allSettled()` | Waits for every Promise to settle |
| `Promise.race()` | Settles with the first Promise to settle |
| `Promise.any()` | Fulfills with the first fulfilled Promise; rejects if all reject |

---

## 9. Understanding the Event Loop

The Event Loop is one of the most important concepts in Node.js.

**The Event Loop coordinates the execution of JavaScript callbacks and asynchronous operations.**

JavaScript executes application code on its main thread, while Node.js uses its runtime facilities, operating-system capabilities, and the libuv library to manage asynchronous work.

The Event Loop allows Node.js to handle many I/O operations without requiring a separate JavaScript thread for every request.

### Main Components

1. Call Stack.
2. Node.js runtime and libuv.
3. Event Loop.
4. Task queues and scheduling mechanisms.
5. Operating-system I/O facilities and worker pool.

### Simplified Architecture

```text
             JavaScript Code
                    |
                    v
              +-----------+
              | Call Stack|
              +-----------+
                    |
                    v
          Node.js Runtime / Libuv
                    |
          +---------+---------+
          |                   |
          v                   v
     OS Async I/O        Worker Pool
          |                   |
          +---------+---------+
                    |
                    v
            Event Loop Phases
                    |
                    v
             Callback Execution
                    |
                    v
                Call Stack
```

This is a conceptual overview. Actual scheduling depends on the type of operation and Node.js runtime implementation.

---

## 10. Call Stack

The Call Stack is a data structure that tracks which JavaScript functions are currently executing.

It follows the LIFO principle:

**Last In, First Out.**

### Example

```js
function first() {
  console.log("First");
  second();
}

function second() {
  console.log("Second");
  third();
}

function third() {
  console.log("Third");
}

first();
```

Output:

```text
First
Second
Third
```

### How the Call Stack Works

1. `first()` enters the stack.
2. `second()` enters the stack.
3. `third()` enters the stack.
4. `third()` completes and leaves.
5. `second()` completes and leaves.
6. `first()` completes and leaves.

The Call Stack manages synchronous JavaScript execution.

### Important

A long-running synchronous function can block the Call Stack and prevent the Event Loop from executing other callbacks.

---

## 11. Callback Queue

The Callback Queue is a general term used to explain how callbacks wait until they can execute.

In browser JavaScript, the term task queue is commonly used.

In Node.js, callbacks are associated with different Event Loop phases rather than one single universal queue.

For example:

```js
console.log("Start");

setTimeout(() => {
  console.log("Timer callback");
}, 0);

console.log("End");
```

Output:

```text
Start
End
Timer callback
```

The timer callback cannot interrupt currently executing synchronous JavaScript.

It becomes eligible after its timer threshold, then runs when the event loop reaches the appropriate stage and the JavaScript thread is available.

**Important:** `setTimeout(callback, 0)` does not mean the callback executes immediately.

---

## 12. Microtask Queue

Microtasks are high-priority scheduled callbacks that are processed at specific points between JavaScript execution tasks and Event Loop phase processing.

Important sources of microtasks include:

- Promise `.then()`.
- Promise `.catch()`.
- Promise `.finally()`.
- `queueMicrotask()`.

### Example

```js
console.log("Start");

setTimeout(() => {
  console.log("Timer");
}, 0);

Promise.resolve().then(() => {
  console.log("Promise");
});

console.log("End");
```

Output:

```text
Start
End
Promise
Timer
```

### Explanation

1. Start is printed.
2. The timer is scheduled.
3. The Promise callback is scheduled as a microtask.
4. End is printed.
5. The current JavaScript execution finishes.
6. The Promise microtask runs.
7. The timer callback runs when its timer phase is processed.

### queueMicrotask()

JavaScript provides `queueMicrotask()` to schedule a microtask directly.

```js
console.log("Start");

queueMicrotask(() => {
  console.log("Microtask executed");
});

console.log("End");
```

Output:

```text
Start
End
Microtask executed
```

---

## 13. Node.js Event Loop Phases

Node.js uses the Event Loop implementation provided by libuv.

The major phases are:

1. Timers.
2. Pending callbacks.
3. Idle, prepare (internal).
4. Poll.
5. Check.
6. Close callbacks.

### Event Loop Phase Diagram

```text
       +---------------------+
       |        Timers       |
       +---------------------+
                  |
                  v
       +---------------------+
       |   Pending Callbacks |
       +---------------------+
                  |
                  v
       +---------------------+
       |   Idle / Prepare    |
       +---------------------+
                  |
                  v
       +---------------------+
       |        Poll         |
       +---------------------+
                  |
                  v
       +---------------------+
       |        Check        |
       +---------------------+
                  |
                  v
       +---------------------+
       |    Close Callbacks  |
       +---------------------+
                  |
                  v
              Next Loop
```

### 1. Timers Phase

Handles callbacks scheduled using:

- `setTimeout()`
- `setInterval()`

A timer callback becomes eligible after its specified threshold, not necessarily at an exact time.

### 2. Pending Callbacks Phase

Executes certain system-level callbacks deferred from previous operations, such as some TCP error callbacks.

### 3. Idle and Prepare Phase

Used internally by libuv. Developers generally do not interact with this phase directly.

### 4. Poll Phase

This phase is responsible for much of the I/O callback processing.

It can:

- Process available I/O events.
- Execute eligible I/O callbacks.
- Wait for new I/O events when appropriate.

### 5. Check Phase

Callbacks scheduled using `setImmediate()` execute in this phase.

### 6. Close Callbacks Phase

Handles certain close-related callbacks.

Example:

```js
socket.on("close", () => {
  console.log("Socket closed");
});
```

**Important:** The Event Loop is not simply a sequence of six ordinary JavaScript queues. Each phase has its own scheduling behaviour.

---

## 14. setTimeout() vs setImmediate()

Both methods schedule callbacks to run later, but they are associated with different Event Loop phases.

### setTimeout()

Schedules a callback after a minimum delay threshold.

```js
setTimeout(() => {
  console.log("Timeout executed");
}, 1000);
```

### setImmediate()

Schedules a callback to execute in the Check phase.

```js
setImmediate(() => {
  console.log("Immediate executed");
});
```

### Difference

| setTimeout() | setImmediate() |
|---|---|
| Executes in the Timers phase | Executes in the Check phase |
| Uses a minimum delay threshold | Schedules for the next Check phase |
| Timing depends on Event Loop scheduling | Runs after Poll processing in the relevant loop iteration |

### Example: Inside an I/O Callback

```js
import fs from "node:fs";

fs.readFile("hello.txt", () => {
  setTimeout(() => {
    console.log("Timeout");
  }, 0);

  setImmediate(() => {
    console.log("Immediate");
  });
});
```

Expected output:

```text
Immediate
Timeout
```

Why?

The file-reading callback executes during I/O processing. After it finishes, the Event Loop proceeds to the Check phase, where `setImmediate()` executes before the next Timers phase.

### Important Interview Question

What happens if you execute `setTimeout(fn, 0)` and `setImmediate(fn)` directly from the main module?

Their relative execution order is not guaranteed. It can depend on runtime and timing conditions.

Do not assume one always runs first.

---

## 15. process.nextTick()

`process.nextTick()` schedules a callback to execute after the current JavaScript operation completes, before the Event Loop continues to its next phase.

Example:

```js
console.log("Start");

process.nextTick(() => {
  console.log("Next Tick");
});

console.log("End");
```

Output:

```text
Start
End
Next Tick
```

### process.nextTick() vs Promise Microtasks

Both are processed before the Event Loop moves on to later phases in common Node.js execution contexts.

However, Node.js processes its next-tick queue before the Promise microtask queue.

Example:

```js
console.log("Start");

Promise.resolve().then(() => {
  console.log("Promise");
});

process.nextTick(() => {
  console.log("Next Tick");
});

console.log("End");
```

Output:

```text
Start
End
Next Tick
Promise
```

### Comparison

| process.nextTick() | Promise.then() |
|---|---|
| Node.js-specific API | Standard JavaScript Promise API |
| Uses the next-tick queue | Uses the microtask queue |
| Processed before Promise microtasks in Node.js | Processed after the next-tick queue |

**Important:** Excessive recursive `process.nextTick()` scheduling can starve the Event Loop and prevent I/O from being processed.

Use it only when its specific scheduling behaviour is needed.

---

## 16. Event Emitters

Node.js provides a built-in `events` module.

It allows developers to create and handle custom events.

The central class is `EventEmitter`.

### Importing EventEmitter

```js
import { EventEmitter } from "node:events";
```

### Basic Example

```js
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("greet", () => {
  console.log("Hello from EventEmitter");
});

emitter.emit("greet");
```

Output:

```text
Hello from EventEmitter
```

### Understanding the Code

- `EventEmitter` creates an event emitter object.
- `on()` registers a listener.
- `emit()` triggers an event.
- When the event is triggered, registered listeners execute synchronously.

### Passing Data with Events

```js
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("userCreated", (user) => {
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

### Important EventEmitter Methods

| Method | Purpose |
|---|---|
| `on()` | Register an event listener |
| `emit()` | Trigger an event |
| `once()` | Register a listener that runs once |
| `off()` | Remove a listener |
| `removeListener()` | Remove a specific listener |
| `removeAllListeners()` | Remove all listeners for an event |
| `listenerCount()` | Count listeners for an event |

### once() Example

```js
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

The listener executes only once.

### Error Events

EventEmitter has special handling for the event named `error`.

If an `error` event is emitted without a registered error listener, Node.js throws the error and may terminate the process.

Example:

```js
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("error", (error) => {
  console.log("Handled error:", error.message);
});

emitter.emit("error", new Error("Something went wrong"));
```

Output:

```text
Handled error: Something went wrong
```

---

## 17. Error Handling in Asynchronous Code

Error handling is essential in backend applications because asynchronous operations can fail for many reasons:

- Database connection failure.
- File not found.
- Network timeout.
- Invalid API response.
- Authentication failure.
- Invalid user input.

### A. Error Handling in Callbacks

Node.js commonly uses error-first callbacks.

```js
import fs from "node:fs";

fs.readFile("missing.txt", "utf-8", (err, data) => {
  if (err) {
    console.log("Error:", err.message);
    return;
  }

  console.log(data);
});
```

### B. Error Handling in Promises

Use `.catch()` to handle Promise rejections.

```js
fetchData()
  .then((data) => {
    console.log(data);
  })
  .catch((error) => {
    console.log("Error:", error.message);
  });
```

### C. Error Handling in Async/Await

Use `try/catch`.

```js
async function readData() {
  try {
    const data = await fs.readFile("hello.txt", "utf-8");

    console.log(data);
  } catch (error) {
    console.log("Error:", error.message);
  }
}
```

### D. Handling Errors in Promise.all()

If one Promise rejects, `Promise.all()` rejects.

```js
async function main() {
  try {
    const results = await Promise.all([
      getUser(),
      getOrders(),
      getProducts()
    ]);

    console.log(results);
  } catch (error) {
    console.log("One operation failed:", error.message);
  }
}
```

If you need to know the outcome of every operation, use `Promise.allSettled()`.

### E. Avoid Unhandled Promise Rejections

Incorrect:

```js
async function main() {
  throw new Error("Something failed");
}

main();
```

The returned Promise rejects, but the caller does not handle the rejection.

Better:

```js
async function main() {
  throw new Error("Something failed");
}

main().catch((error) => {
  console.error(error);
});
```

For an application, handle errors at the appropriate boundary instead of relying on process-level event handlers as a replacement for proper error handling.

---

## 18. Practical Project: Asynchronous Task Manager

Build a small application that uses asynchronous programming concepts.

### Features

- Add tasks.
- Retrieve tasks.
- Simulate asynchronous task processing.
- Emit events when tasks are created.
- Handle errors.
- Use Promises and async/await.

### Project Structure

```text
async-task-manager/
│
├── index.js
│
└── package.json
```

### index.js

```js
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

const tasks = [];

function delay(ms) {
  return new Promise((resolve) => {
    setTimeout(resolve, ms);
  });
}

async function createTask(title) {
  if (!title || !title.trim()) {
    throw new Error("Task title is required");
  }

  await delay(1000);

  const task = {
    id: tasks.length + 1,
    title,
    status: "completed"
  };

  tasks.push(task);

  emitter.emit("taskCreated", task);

  return task;
}

function getTasks() {
  return Promise.resolve(tasks);
}

emitter.on("taskCreated", (task) => {
  console.log("New task created:", task);
});

async function main() {
  try {
    console.log("Creating task...");

    const task = await createTask("Learn Event Loop");

    console.log("Task result:", task);

    const allTasks = await getTasks();

    console.log("All tasks:", allTasks);
  } catch (error) {
    console.log("Error:", error.message);
  }
}

main();
```

### Concepts Used

| Concept | Where Used |
|---|---|
| Promise | `delay()` |
| Async/Await | `createTask()` and `main()` |
| setTimeout | Simulated delay |
| EventEmitter | `taskCreated` event |
| try/catch | Error handling |
| Array | Task storage |

This is a learning project. It uses an in-memory array rather than a database.

---

## 19. Interview Questions and Answers

### Q1. What is asynchronous programming?

It is a programming approach that allows operations to complete later without blocking the main execution thread while waiting.

### Q2. What is the difference between synchronous and asynchronous code?

Synchronous code executes sequentially and waits for each operation. Asynchronous code allows certain operations to complete later while JavaScript continues executing other work.

### Q3. What is blocking code?

Blocking code prevents the JavaScript thread from continuing until the current operation completes.

### Q4. What is non-blocking code?

Non-blocking code allows JavaScript to continue executing while an asynchronous operation is pending.

### Q5. What is a callback?

A callback is a function passed to another function to be executed at a later time or at a particular point in its execution.

### Q6. What is callback hell?

It is deeply nested callback code that becomes difficult to read, maintain, and debug.

### Q7. What is a Promise?

A Promise represents the eventual completion or failure of an asynchronous operation.

### Q8. What are the three states of a Promise?

Pending, fulfilled, and rejected.

### Q9. What is Promise chaining?

It is connecting multiple `.then()` handlers so that the result of one asynchronous operation can be used by the next.

### Q10. What is async/await?

It is JavaScript syntax that makes Promise-based asynchronous code easier to write and understand.

### Q11. Does await block the entire Node.js application?

No. It suspends the surrounding async function until the awaited Promise settles. Other JavaScript work can continue.

### Q12. What is the Event Loop?

It is the mechanism that coordinates execution of asynchronous callbacks and I/O events in Node.js.

### Q13. What is the Call Stack?

It is the data structure that tracks currently executing JavaScript function calls.

### Q14. What is the Microtask Queue?

It holds scheduled microtasks, including Promise handlers and callbacks registered through `queueMicrotask()`.

### Q15. What is the difference between the Microtask Queue and Callback Queue?

Microtasks are processed at specific checkpoints before the Event Loop continues to later phases. Node.js also maintains phase-specific callback queues for operations such as timers and I/O.

### Q16. What are the major phases of the Node.js Event Loop?

Timers, pending callbacks, idle/prepare, poll, check, and close callbacks.

### Q17. What is the difference between setTimeout() and setImmediate()?

`setTimeout()` schedules a callback after a minimum delay threshold. `setImmediate()` schedules a callback for the Check phase.

### Q18. What is process.nextTick()?

It schedules a callback to execute after the current JavaScript operation completes and before the Event Loop proceeds to later phases.

### Q19. What is the difference between process.nextTick() and Promise.then()?

`process.nextTick()` uses Node.js's next-tick queue. Promise handlers use the microtask queue. Node.js processes the next-tick queue before Promise microtasks.

### Q20. What is EventEmitter?

It is a built-in Node.js class that allows objects to emit named events and register listeners to handle them.

### Q21. What is the difference between on() and once()?

`on()` registers a listener that can run multiple times. `once()` registers a listener that runs only once.

### Q22. What is Promise.all()?

It runs multiple Promise-based operations concurrently and fulfills when all fulfill. It rejects when one of them rejects.

### Q23. What is the purpose of try/catch in async functions?

It handles errors thrown inside the async function, including rejected Promises awaited within the try block.

### Q24. Why is asynchronous programming important in Node.js?

It allows Node.js to handle I/O-heavy applications efficiently without blocking the main JavaScript thread while waiting for operations.

---

## 20. Practical Assignments

### Beginner Level

- [ ] Print messages using setTimeout().
- [ ] Create a callback-based function.
- [ ] Convert a callback example into a Promise.
- [ ] Use `.then()` and `.catch()`.
- [ ] Write an async function using await.
- [ ] Handle an error using try/catch.

### Intermediate Level

- [ ] Create a Promise-based file-reading function.
- [ ] Implement Promise chaining.
- [ ] Compare Promise.all() and Promise.allSettled().
- [ ] Practise setTimeout() and setImmediate().
- [ ] Practise process.nextTick() and Promise microtasks.
- [ ] Create a custom EventEmitter.

### Advanced Level

- [ ] Build an asynchronous task manager.
- [ ] Simulate multiple API requests using Promise.all().
- [ ] Build an event-based notification system.
- [ ] Handle asynchronous errors in a REST API.
- [ ] Investigate Event Loop behaviour using practical experiments.

---

## 21. Event Loop Output-Based Practice

Predict the output before running each program.

### Question 1

```js
console.log("A");

setTimeout(() => {
  console.log("B");
}, 0);

console.log("C");
```

### Question 2

```js
console.log("A");

Promise.resolve().then(() => {
  console.log("B");
});

console.log("C");
```

### Question 3

```js
console.log("A");

process.nextTick(() => {
  console.log("B");
});

Promise.resolve().then(() => {
  console.log("C");
});

console.log("D");
```

### Question 4

```js
console.log("A");

setTimeout(() => {
  console.log("B");
}, 0);

setImmediate(() => {
  console.log("C");
});

console.log("D");
```

Note: The relative order of B and C in Question 4 is not guaranteed when run directly from the main module.

### Question 5

```js
async function test() {
  console.log("A");

  await Promise.resolve();

  console.log("B");
}

console.log("C");

test();

console.log("D");
```

### Answers

**Question 1:**

```text
A
C
B
```

**Question 2:**

```text
A
C
B
```

**Question 3:**

```text
A
D
B
C
```

**Question 4:**

```text
A
D
B and C (order may vary)
```

**Question 5:**

```text
C
A
D
B
```

---

## 22. Final Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| Synchronous | Executes sequentially |
| Asynchronous | Allows operations to complete later |
| Blocking | Prevents JavaScript from continuing |
| Non-blocking | Allows JavaScript to continue during pending I/O |
| Callback | Function passed to another function |
| Callback Hell | Deeply nested callbacks |
| Promise | Represents eventual completion or failure |
| resolve() | Fulfills a Promise |
| reject() | Rejects a Promise |
| then() | Handles fulfillment |
| catch() | Handles rejection |
| finally() | Runs after settlement |
| async | Declares an async function |
| await | Waits for a Promise inside an async function |
| Call Stack | Tracks executing functions |
| Event Loop | Coordinates asynchronous callback execution |
| Microtask | Promise handlers and queueMicrotask callbacks |
| setTimeout() | Timer scheduling |
| setImmediate() | Check phase scheduling |
| process.nextTick() | Node.js next-tick queue |
| EventEmitter | Custom event handling |
| Promise.all() | Concurrent Promise coordination |

## 23. What You Must Understand Before Moving Ahead

You should be able to explain these concepts without memorizing definitions:

1. Why does Node.js use asynchronous programming?
2. How does non-blocking I/O work?
3. Why does callback hell occur?
4. How do Promises solve callback hell?
5. How does async/await work internally at a conceptual level?
6. What is the role of the Call Stack?
7. How does the Event Loop process asynchronous callbacks?
8. What is the difference between the next-tick queue and Promise microtasks?
9. What is the difference between setTimeout() and setImmediate()?
10. How does EventEmitter work?

**Recommended practice:** Run all five output-based questions using Node.js. Change the order of callbacks and add more microtasks to observe how the output changes.

**Next Module: Module 7 — Streams and Buffers in Node.js.**