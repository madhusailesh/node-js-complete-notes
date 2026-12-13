# Module 2: Core JavaScript for Node.js

## 1. let, const, and var

JavaScript provides three keywords to declare variables:

- `var`
- `let`
- `const`

A variable is a named storage location used to store data.

### 1.1 var

`var` is the older way of declaring variables in JavaScript.

**Characteristics:**
- Function-scoped.
- Can be redeclared.
- Can be reassigned.
- Can be accessed before declaration due to hoisting, but its initial value is `undefined`.

Example:

```javascript
var name = "Madhu";

console.log(name);

// Reassignment
name = "Sailesh";

console.log(name);

// Redeclaration
var name = "Developer";

console.log(name);
```

Output:

```text
Madhu
Sailesh
Developer
```

### 1.2 let

`let` was introduced in ES6 (ECMAScript 2015).

It is used when a variable's value needs to change.

**Characteristics:**
- Block-scoped.
- Can be reassigned.
- Cannot be redeclared in the same scope.
- Hoisted but inaccessible before declaration because of the Temporal Dead Zone (TDZ).

Example:

```javascript
let age = 22;

console.log(age);

age = 23;

console.log(age);
```

Output:

```text
22
23
```

Redeclaration in the same scope is not allowed:

```javascript
let age = 22;

// SyntaxError
let age = 23;
```

### 1.3 const

`const` is used to declare variables that cannot be reassigned.

**Characteristics:**
- Block-scoped.
- Cannot be reassigned.
- Cannot be redeclared in the same scope.
- Must be initialized during declaration.
- Hoisted but inaccessible before declaration due to TDZ.

Example:

```javascript
const name = "Madhu";

console.log(name);
```

This is invalid:

```javascript
const age = 22;

age = 23; // TypeError
```

### Important: const with Objects and Arrays

`const` prevents reassignment of the variable, not modification of the object or array it references.

Example:

```javascript
const user = {
    name: "Madhu",
    age: 22
};

user.age = 23;

console.log(user);
```

Output:

```text
{ name: 'Madhu', age: 23 }
```

This is allowed.

However:

```javascript
const user = { name: "Madhu" };

user = { name: "Sailesh" }; // TypeError
```

### var vs let vs const

| Feature | var | let | const |
|---|---|---|---|
| Scope | Function | Block | Block |
| Reassignment | Yes | Yes | No |
| Redeclaration in same scope | Yes | No | No |
| Initialization required | No | No | Yes |
| Hoisting | Yes | Yes | Yes |
| TDZ | No | Yes | Yes |

### What is Hoisting?

Hoisting is JavaScript's behavior of processing declarations before executing code in their scope.

Example:

```javascript
console.log(a);
var a = 10;
```

Output:

```text
undefined
```

Conceptually, this behaves like:

```javascript
var a;

console.log(a);

a = 10;
```

For `let` and `const`, accessing the variable before its declaration results in a ReferenceError because of the Temporal Dead Zone.

### Best Practice in Node.js

- Use `const` by default.
- Use `let` when reassignment is necessary.
- Avoid `var` in modern JavaScript unless maintaining legacy code.

---

## 2. Functions and Arrow Functions

A function is a reusable block of code designed to perform a particular task.

Functions help make code modular, reusable, and easier to maintain.

### 2.1 Function Declaration

Syntax:

```javascript
function functionName(parameters) {
    // Code
}
```

Example:

```javascript
function add(a, b) {
    return a + b;
}

const result = add(10, 20);

console.log(result);
```

Output:

```text
30
```

Explanation:

- `function`: Keyword used to declare a function.
- `add`: Function name.
- `a, b`: Parameters.
- `return`: Sends a value back to the caller.
- `add(10, 20)`: Function invocation.

### 2.2 Function Expression

A function can also be stored inside a variable.

```javascript
const add = function(a, b) {
    return a + b;
};

console.log(add(10, 20));
```

Output:

```text
30
```

Unlike function declarations, function expressions assigned to `const` cannot be called before initialization.

### 2.3 Arrow Functions

Arrow functions were introduced in ES6.

They provide a shorter syntax for writing functions.

Syntax:

```javascript
const functionName = (parameters) => {
    // Code
};
```

Example:

```javascript
const add = (a, b) => {
    return a + b;
};

console.log(add(10, 20));
```

Output:

```text
30
```

### Short Arrow Function

If the function contains only one expression, we can omit curly braces and the `return` keyword.

```javascript
const add = (a, b) => a + b;

console.log(add(10, 20));
```

Output:

```text
30
```

### Different Arrow Function Syntaxes

```javascript
// No parameters
const greet = () => "Hello";

// One parameter
const square = n => n * n;

// Multiple parameters
const add = (a, b) => a + b;

// Multiple statements
const calculate = (a, b) => {
    const result = a + b;
    return result;
};

// Returning an object
const getUser = () => ({
    name: "Madhu",
    age: 22
});
```

### 2.4 Regular Function vs Arrow Function

| Regular Function | Arrow Function |
|---|---|
| Uses `function` keyword. | Uses `=>`. |
| Has its own `this` depending on how it is called. | Inherits `this` lexically from the surrounding scope. |
| Can be used as a constructor with `new`. | Cannot be used as a constructor. |
| Has its own `arguments` object. | Does not have its own `arguments` object. |
| Can be hoisted when declared as a function declaration. | Variable initialization rules apply. |

### What is this?

`this` refers to the value determined by the function's execution context.

Regular function:

```javascript
const user = {
    name: "Madhu",

    greet() {
        console.log(this.name);
    }
};

user.greet();
```

Output:

```text
Madhu
```

Arrow function:

```javascript
const user = {
    name: "Madhu",

    greet: () => {
        console.log(this.name);
    }
};

user.greet();
```

Here, the arrow function does not receive `this` from the `user` object. It inherits `this` from its surrounding lexical scope.

Therefore, avoid using arrow functions for object methods when you need the method's `this` to refer to that object.

### Real-World Use in Node.js

```javascript
const users = [
    { name: "Madhu", age: 22 },
    { name: "Rahul", age: 23 }
];

const names = users.map(user => user.name);

console.log(names);
```

Output:

```text
[ 'Madhu', 'Rahul' ]
```

---

## 3. Arrays and Objects

Arrays and objects are two fundamental data structures in JavaScript.

They are used extensively in Node.js to store, organize, and process application data.

### 3.1 Arrays

An array is an ordered collection of values stored in a single variable.

Example:

```javascript
const fruits = ["Apple", "Banana", "Orange"];

console.log(fruits);
console.log(fruits[0]);
console.log(fruits[1]);
```

Output:

```text
[ 'Apple', 'Banana', 'Orange' ]
Apple
Banana
```

JavaScript arrays use zero-based indexing.

The first element is at index `0`.

### Array Methods

**1. push()**

Adds an element to the end.

```javascript
const numbers = [10, 20];

numbers.push(30);

console.log(numbers);
```

Output:

```text
[10, 20, 30]
```

**2. pop()**

Removes the last element.

```javascript
const numbers = [10, 20, 30];

numbers.pop();

console.log(numbers);
```

Output:

```text
[10, 20]
```

**3. unshift()**

Adds an element at the beginning.

```javascript
const numbers = [20, 30];

numbers.unshift(10);

console.log(numbers);
```

Output:

```text
[10, 20, 30]
```

**4. shift()**

Removes the first element.

```javascript
const numbers = [10, 20, 30];

numbers.shift();

console.log(numbers);
```

Output:

```text
[20, 30]
```

**5. map()**

Creates a new array by transforming each element.

```javascript
const numbers = [1, 2, 3, 4];

const doubled = numbers.map(num => num * 2);

console.log(doubled);
```

Output:

```text
[2, 4, 6, 8]
```

**6. filter()**

Creates a new array containing elements that satisfy a condition.

```javascript
const numbers = [10, 15, 20, 25, 30];

const result = numbers.filter(num => num > 20);

console.log(result);
```

Output:

```text
[25, 30]
```

**7. find()**

Returns the first element that satisfies a condition.

```javascript
const users = [
    { id: 1, name: "Madhu" },
    { id: 2, name: "Rahul" }
];

const user = users.find(user => user.id === 2);

console.log(user);
```

Output:

```text
{ id: 2, name: 'Rahul' }
```

**8. reduce()**

Reduces an array to a single accumulated value.

```javascript
const numbers = [10, 20, 30, 40];

const total = numbers.reduce((sum, num) => sum + num, 0);

console.log(total);
```

Output:

```text
100
```

**9. includes()**

Checks whether an array contains a particular value.

```javascript
const fruits = ["Apple", "Banana"];

console.log(fruits.includes("Apple"));
```

Output:

```text
true
```

### 3.2 Objects

An object is a collection of key-value pairs.

Objects are commonly used to represent real-world entities and application data.

Example:

```javascript
const user = {
    name: "Madhu",
    age: 22,
    branch: "EEE",
    skills: ["JavaScript", "Node.js", "React"]
};

console.log(user);
console.log(user.name);
console.log(user.age);
```

Output:

```text
{
  name: 'Madhu',
  age: 22,
  branch: 'EEE',
  skills: [ 'JavaScript', 'Node.js', 'React' ]
}
Madhu
22
```

### Accessing Object Properties

Dot notation:

```javascript
console.log(user.name);
```

Bracket notation:

```javascript
console.log(user["name"]);
```

Bracket notation is useful when property names are dynamic.

```javascript
const key = "age";

console.log(user[key]);
```

### Adding Properties

```javascript
user.email = "madhu@example.com";
```

### Updating Properties

```javascript
user.age = 23;
```

### Deleting Properties

```javascript
delete user.branch;
```

### Object Methods

```javascript
const user = {
    name: "Madhu",
    greet() {
        return `Hello, ${this.name}`;
    }
};

console.log(user.greet());
```

Output:

```text
Hello, Madhu
```

### Object Utility Methods

```javascript
const user = {
    name: "Madhu",
    age: 22
};

console.log(Object.keys(user));
console.log(Object.values(user));
console.log(Object.entries(user));
```

Output:

```text
[ 'name', 'age' ]
[ 'Madhu', 22 ]
[ [ 'name', 'Madhu' ], [ 'age', 22 ] ]
```

### Real-World Node.js Example

An API may return user data in object format:

```javascript
const user = {
    id: 101,
    name: "Madhu",
    email: "madhu@example.com",
    role: "student"
};
```

An array of objects is commonly used to represent multiple database records:

```javascript
const users = [
    { id: 1, name: "Madhu" },
    { id: 2, name: "Rahul" },
    { id: 3, name: "Aman" }
];
```

---

## 4. Destructuring

### Definition

Destructuring is an ES6 feature that allows us to extract values from arrays or properties from objects and assign them to variables.

It makes code shorter and more readable.

### 4.1 Array Destructuring

Example:

```javascript
const numbers = [10, 20, 30];

const [a, b, c] = numbers;

console.log(a);
console.log(b);
console.log(c);
```

Output:

```text
10
20
30
```

The variables receive values according to their positions.

### Skipping Elements

```javascript
const numbers = [10, 20, 30];

const [first, , third] = numbers;

console.log(first);
console.log(third);
```

Output:

```text
10
30
```

### Default Values

```javascript
const numbers = [10];

const [a, b = 20] = numbers;

console.log(a, b);
```

Output:

```text
10 20
```

### 4.2 Object Destructuring

Example:

```javascript
const user = {
    name: "Madhu",
    age: 22,
    branch: "EEE"
};

const { name, age, branch } = user;

console.log(name);
console.log(age);
console.log(branch);
```

Output:

```text
Madhu
22
EEE
```

Object destructuring uses property names rather than positions.

### Renaming Variables

```javascript
const user = {
    name: "Madhu",
    age: 22
};

const { name: userName, age: userAge } = user;

console.log(userName);
console.log(userAge);
```

Output:

```text
Madhu
22
```

### Default Values

```javascript
const user = {
    name: "Madhu"
};

const { name, age = 22 } = user;

console.log(name, age);
```

Output:

```text
Madhu 22
```

### 4.3 Nested Destructuring

```javascript
const user = {
    name: "Madhu",
    address: {
        city: "Burla",
        state: "Odisha"
    }
};

const {
    address: { city, state }
} = user;

console.log(city);
console.log(state);
```

Output:

```text
Burla
Odisha
```

### 4.4 Function Parameter Destructuring

This is particularly useful in backend development.

```javascript
const user = {
    name: "Madhu",
    email: "madhu@example.com"
};

function createUser({ name, email }) {
    console.log(name);
    console.log(email);
}

createUser(user);
```

Output:

```text
Madhu
madhu@example.com
```

### Real-World Use in Node.js

```javascript
const user = {
    name: "Madhu",
    email: "madhu@example.com",
    password: "secret123"
};

const { name, email } = user;

console.log(name, email);
```

Destructuring allows us to extract only the required properties.

---

## 5. Spread and Rest Operators

Both spread and rest use three dots (`...`), but their purposes are different.

### 5.1 Spread Operator

The spread operator expands an iterable or object into individual elements or properties.

It is commonly used with arrays and objects.

**Array Example**

```javascript
const arr1 = [10, 20, 30];

const arr2 = [...arr1, 40, 50];

console.log(arr2);
```

Output:

```text
[10, 20, 30, 40, 50]
```

**Combining Arrays**

```javascript
const first = [1, 2, 3];
const second = [4, 5, 6];

const result = [...first, ...second];

console.log(result);
```

Output:

```text
[1, 2, 3, 4, 5, 6]
```

**Object Example**

```javascript
const user = {
    name: "Madhu",
    age: 22
};

const updatedUser = {
    ...user,
    city: "Burla"
};

console.log(updatedUser);
```

Output:

```text
{
    name: 'Madhu',
    age: 22,
    city: 'Burla'
}
```

**Updating Object Properties**

```javascript
const user = {
    name: "Madhu",
    age: 22
};

const updatedUser = {
    ...user,
    age: 23
};

console.log(updatedUser);
```

Output:

```text
{ name: 'Madhu', age: 23 }
```

The later property value overrides the earlier one.

### Important: Shallow Copy

Spread creates a shallow copy, not a deep copy.

```javascript
const user = {
    name: "Madhu",
    address: {
        city: "Burla"
    }
};

const copy = { ...user };

copy.address.city = "Sambalpur";

console.log(user.address.city);
```

Output:

```text
Sambalpur
```

The nested object is still shared between the original and copied objects.

### 5.2 Rest Operator

The rest operator collects multiple values into a single array or object.

**Rest in Functions**

```javascript
function sum(...numbers) {
    return numbers.reduce((total, num) => total + num, 0);
}

console.log(sum(10, 20, 30, 40));
```

Output:

```text
100
```

Here, `...numbers` collects all remaining arguments into an array.

**Rest in Array Destructuring**

```javascript
const numbers = [10, 20, 30, 40, 50];

const [first, second, ...remaining] = numbers;

console.log(first);
console.log(second);
console.log(remaining);
```

Output:

```text
10
20
[30, 40, 50]
```

**Rest in Object Destructuring**

```javascript
const user = {
    name: "Madhu",
    age: 22,
    email: "madhu@example.com"
};

const { name, ...otherDetails } = user;

console.log(name);
console.log(otherDetails);
```

Output:

```text
Madhu
{ age: 22, email: 'madhu@example.com' }
```

### Spread vs Rest

| Spread | Rest |
|---|---|
| Expands values. | Collects values. |
| Used to copy or combine arrays and objects. | Used to collect function arguments or remaining properties. |
| Appears in expressions and function calls. | Appears in function parameters and destructuring patterns. |

---

## 6. Template Literals

### Definition

Template literals are a JavaScript feature that allows us to create strings using backticks (`` ` ``).

They were introduced in ES6.

They support:
- Variable interpolation.
- Expressions inside strings.
- Multi-line strings.

### 6.1 String Interpolation

Instead of concatenating strings using `+`, use `${}`.

Example:

```javascript
const name = "Madhu";
const age = 22;

console.log(`My name is ${name} and I am ${age} years old.`);
```

Output:

```text
My name is Madhu and I am 22 years old.
```

### 6.2 Expressions

```javascript
const a = 10;
const b = 20;

console.log(`Total: ${a + b}`);
```

Output:

```text
Total: 30
```

### 6.3 Multi-Line Strings

```javascript
const message = `
Welcome to Node.js.
Learning backend development.
Building real-world projects.
`;

console.log(message);
```

### Real-World Backend Example

```javascript
const user = {
    name: "Madhu",
    role: "Developer"
};

const message = `Welcome ${user.name}, your role is ${user.role}`;

console.log(message);
```

Template literals are useful for creating dynamic messages, logs, and HTML strings.

---

## 7. Callbacks

### Definition

A callback is a function passed as an argument to another function, which can be invoked by that function.

Callbacks are commonly used in JavaScript to handle asynchronous operations.

### Basic Example

```javascript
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
- `sayWelcome` is passed as an argument.
- `callback` receives that function.
- `callback()` executes it.

### Synchronous Callback

A callback does not have to be asynchronous.

```javascript
function calculate(a, b, callback) {
    const result = a + b;

    callback(result);
}

calculate(10, 20, result => {
    console.log(result);
});
```

Output:

```text
30
```

### Asynchronous Callback

Node.js commonly uses callbacks for asynchronous operations.

Example using the File System module:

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

Expected output:

```text
Start
End
File content
```

The callback executes after the file-reading operation completes.

### Error-First Callback Pattern

Node.js traditionally uses an error-first callback pattern.

The first argument represents the error, and the second argument generally represents the result.

```javascript
(err, data) => {
    if (err) {
        console.error(err);
        return;
    }

    console.log(data);
}
```

This pattern helps handle errors consistently.

### Callback Hell

Callback hell occurs when multiple asynchronous callbacks are deeply nested.

Example:

```javascript
getUser(userId, (err, user) => {
    if (err) return console.error(err);

    getOrders(user.id, (err, orders) => {
        if (err) return console.error(err);

        getPayment(orders[0].id, (err, payment) => {
            if (err) return console.error(err);

            console.log(payment);
        });
    });
});
```

Problems:
- Difficult to read.
- Difficult to maintain.
- Error handling becomes complicated.
- Deep nesting makes debugging harder.

### Solution

Use Promises and async/await to manage asynchronous operations more clearly.

---

## 8. Promises

### Definition

A Promise is a JavaScript object that represents the eventual completion or failure of an asynchronous operation.

A Promise can be in one of three states:

1. Pending – Operation is still in progress.
2. Fulfilled – Operation completed successfully.
3. Rejected – Operation failed.

Once fulfilled or rejected, a Promise is settled and its state cannot change.

### Creating a Promise

Syntax:

```javascript
const promise = new Promise((resolve, reject) => {
    // Asynchronous operation

    if (success) {
        resolve("Success");
    } else {
        reject("Error");
    }
});
```

### Example

```javascript
const myPromise = new Promise((resolve, reject) => {
    const success = true;

    if (success) {
        resolve("Operation successful");
    } else {
        reject("Operation failed");
    }
});

myPromise
    .then(result => {
        console.log(result);
    })
    .catch(error => {
        console.log(error);
    });
```

Output:

```text
Operation successful
```

### Important Promise Methods

**1. then()**

Executes when a Promise is fulfilled.

```javascript
promise.then(result => {
    console.log(result);
});
```

**2. catch()**

Handles Promise rejection.

```javascript
promise.catch(error => {
    console.log(error);
});
```

**3. finally()**

Executes after the Promise settles, regardless of success or failure.

```javascript
promise.finally(() => {
    console.log("Operation completed");
});
```

### Promise Chaining

Promises allow asynchronous operations to be chained.

```javascript
function getNumber() {
    return Promise.resolve(10);
}

getNumber()
    .then(number => {
        return number * 2;
    })
    .then(result => {
        return result + 5;
    })
    .then(finalResult => {
        console.log(finalResult);
    });
```

Output:

```text
25
```

### Promise Utility Methods

**Promise.all()**

Waits for all Promises to fulfill. Rejects if any input Promise rejects.

```javascript
const p1 = Promise.resolve(10);
const p2 = Promise.resolve(20);
const p3 = Promise.resolve(30);

Promise.all([p1, p2, p3])
    .then(result => console.log(result))
    .catch(error => console.log(error));
```

Output:

```text
[10, 20, 30]
```

**Promise.allSettled()**

Waits until all Promises settle, regardless of success or failure.

```javascript
Promise.allSettled([
    Promise.resolve("Success"),
    Promise.reject("Failed")
]).then(result => console.log(result));
```

**Promise.race()**

Returns the result of the first Promise that settles.

```javascript
Promise.race([
    Promise.resolve("First"),
    Promise.resolve("Second")
]).then(result => console.log(result));
```

Output:

```text
First
```

**Promise.any()**

Returns the first fulfilled Promise. It rejects with an AggregateError if all input Promises reject.

```javascript
Promise.any([
    Promise.reject("Error 1"),
    Promise.resolve("Success"),
    Promise.reject("Error 2")
]).then(result => console.log(result));
```

Output:

```text
Success
```

### Important Interview Question

**Q. What is the difference between Promise.all() and Promise.allSettled()?**

Answer:

`Promise.all()` rejects as soon as an input Promise rejects, whereas `Promise.allSettled()` waits for every input Promise to settle and returns the outcome of each one.

---

## 9. Async/Await

### Definition

Async/await is a modern JavaScript syntax for working with Promises.

It makes asynchronous code easier to read and write.

It was introduced in ES2017.

### async Keyword

The `async` keyword declares an asynchronous function.

An async function always returns a Promise.

Example:

```javascript
async function greet() {
    return "Hello Node.js";
}

greet().then(result => console.log(result));
```

Output:

```text
Hello Node.js
```

### await Keyword

The `await` keyword pauses the execution of the surrounding async function until the Promise settles.

It does not block the entire JavaScript thread.

Example:

```javascript
function getData() {
    return new Promise(resolve => {
        setTimeout(() => {
            resolve("Data received");
        }, 2000);
    });
}

async function fetchData() {
    console.log("Start");

    const result = await getData();

    console.log(result);

    console.log("End");
}

fetchData();
```

Output:

```text
Start
Data received
End
```

### Async/Await vs Promise

Promise:

```javascript
getData()
    .then(result => {
        console.log(result);
    })
    .catch(error => {
        console.log(error);
    });
```

Async/await:

```javascript
async function fetchData() {
    try {
        const result = await getData();

        console.log(result);
    } catch (error) {
        console.log(error);
    }
}

fetchData();
```

### Sequential vs Parallel Execution

**Sequential Execution**

```javascript
async function getUsers() {
    const user1 = await fetchUser(1);
    const user2 = await fetchUser(2);

    console.log(user1, user2);
}
```

The second operation starts only after the first awaited operation completes.

**Parallel Execution**

```javascript
async function getUsers() {
    const [user1, user2] = await Promise.all([
        fetchUser(1),
        fetchUser(2)
    ]);

    console.log(user1, user2);
}
```

Both operations are initiated before waiting for their combined result.

### Real-World Node.js Example

```javascript
const fs = require("node:fs/promises");

async function readFile() {
    try {
        const data = await fs.readFile("hello.txt", "utf8");

        console.log(data);
    } catch (error) {
        console.error("File reading failed:", error.message);
    }
}

readFile();
```

This is commonly used for database queries, API calls, and file operations.

---

## 10. try/catch

### Definition

`try/catch` is used to handle errors in JavaScript without unnecessarily terminating the entire application.

It allows developers to catch and manage exceptions.

### Syntax

```javascript
try {
    // Code that may throw an error
} catch (error) {
    // Handle error
}
```

### Example

```javascript
try {
    const result = 10 / 0;

    console.log(result);

    throw new Error("Something went wrong");
} catch (error) {
    console.log(error.message);
}
```

Output:

```text
Infinity
Something went wrong
```

Note: Division by zero in JavaScript produces `Infinity`; it does not automatically throw an error.

### try/catch/finally

The `finally` block executes after the try/catch flow, regardless of whether an exception occurred.

```javascript
try {
    console.log("Executing operation");

    throw new Error("Failed");
} catch (error) {
    console.log(error.message);
} finally {
    console.log("Cleanup completed");
}
```

Output:

```text
Executing operation
Failed
Cleanup completed
```

### Error Handling with Async/Await

```javascript
async function getUser() {
    try {
        const response = await fetch("https://invalid.example");

        if (!response.ok) {
            throw new Error("Request failed");
        }

        const data = await response.json();

        console.log(data);
    } catch (error) {
        console.error(error.message);
    }
}

getUser();
```

### Important: Promise Error Handling

A `try/catch` block catches errors from an awaited Promise inside the try block.

It does not automatically catch errors from an unrelated Promise that is not awaited.

Example:

```javascript
async function test() {
    try {
        await Promise.reject(new Error("Failed"));
    } catch (error) {
        console.log(error.message);
    }
}

test();
```

Output:

```text
Failed
```

### Real-World Backend Use

In a backend application, try/catch is commonly used for:

- Database errors.
- File operations.
- API requests.
- Authentication operations.
- Data validation.
- Handling unexpected exceptions.

---

## 11. ES Modules (ESM)

### Definition

ES Modules is the standardized JavaScript module system.

It allows developers to divide application code into separate files and share functionality using `import` and `export`.

It is the modern module system used by JavaScript.

### Why Do We Need Modules?

Suppose an application has:

- User authentication.
- Product management.
- Payment processing.
- Database connection.

Keeping all the code in one file makes the application difficult to maintain.

Modules allow us to separate code into reusable files.

### Enabling ES Modules in Node.js

There are two common ways:

**Method 1: package.json**

```json
{
    "type": "module"
}
```

**Method 2: .mjs extension**

Use `.mjs` for ES module files.

### Named Export

Create `math.js`:

```javascript
export const add = (a, b) => a + b;

export const subtract = (a, b) => a - b;
```

Create `app.js`:

```javascript
import { add, subtract } from "./math.js";

console.log(add(10, 20));
console.log(subtract(20, 10));
```

Output:

```text
30
10
```

### Default Export

Create `user.js`:

```javascript
const user = {
    name: "Madhu",
    age: 22
};

export default user;
```

Create `app.js`:

```javascript
import user from "./user.js";

console.log(user);
```

### Renaming Imports

```javascript
import { add as sum } from "./math.js";

console.log(sum(10, 20));
```

### Importing Everything

```javascript
import * as math from "./math.js";

console.log(math.add(10, 20));
console.log(math.subtract(20, 10));
```

### Important ESM Features

- Uses `import` and `export`.
- Supports named and default exports.
- Has a standardized module system.
- Supports top-level await in Node.js ES modules.
- Uses explicit relative file extensions in typical Node.js ESM imports.

---

## 12. CommonJS Modules (CJS)

### Definition

CommonJS is a module system traditionally used by Node.js.

It allows developers to export and import code using `module.exports`, `exports`, and `require()`.

### Exporting a Module

Create `math.js`:

```javascript
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

module.exports = {
    add,
    subtract
};
```

### Importing a Module

Create `app.js`:

```javascript
const math = require("./math");

console.log(math.add(10, 20));
console.log(math.subtract(20, 10));
```

Output:

```text
30
10
```

### Exporting a Single Function

`greet.js`:

```javascript
function greet(name) {
    return `Hello ${name}`;
}

module.exports = greet;
```

`app.js`:

```javascript
const greet = require("./greet");

console.log(greet("Madhu"));
```

Output:

```text
Hello Madhu
```

### exports vs module.exports

CommonJS provides both `exports` and `module.exports`.

Initially:

```javascript
exports === module.exports
```

Both refer to the same exported object.

Example:

```javascript
exports.add = (a, b) => a + b;
exports.subtract = (a, b) => a - b;
```

This works because properties are added to the shared exports object.

However, this is different:

```javascript
exports = {
    add: (a, b) => a + b
};
```

This only reassigns the local `exports` variable and does not replace the actual exported value.

For replacing the exported value, use:

```javascript
module.exports = {
    add: (a, b) => a + b
};
```

---

## 13. import/export

`import` and `export` are the keywords used in the ES Modules system.

They allow code to be shared between JavaScript files.

### Export Types

There are two major types:

1. Named export.
2. Default export.

### Named Export

A module can export multiple named values.

`math.js`:

```javascript
export function add(a, b) {
    return a + b;
}

export function multiply(a, b) {
    return a * b;
}
```

`app.js`:

```javascript
import { add, multiply } from "./math.js";

console.log(add(10, 20));
console.log(multiply(10, 20));
```

### Default Export

A module can have one default export.

`user.js`:

```javascript
const user = {
    name: "Madhu",
    role: "Developer"
};

export default user;
```

`app.js`:

```javascript
import user from "./user.js";

console.log(user.name);
```

### Named vs Default Export

| Named Export | Default Export |
|---|---|
| Can export multiple values. | One default export per module. |
| Imported using matching names unless renamed. | Can be imported using any local name. |
| Usually uses curly braces during import. | Does not require curly braces. |
| Example: `export const add = ...` | Example: `export default user` |

### Important Difference: ESM vs CommonJS

| ES Modules | CommonJS |
|---|---|
| Uses `import` and `export`. | Uses `require()` and `module.exports`. |
| Standardized JavaScript module system. | Traditional Node.js module system. |
| Supports static module structure. | Supports runtime `require()` calls. |
| Supports top-level await in Node.js. | Does not support top-level await in the same way. |
| Can use `.mjs` or `"type": "module"`. | Can use `.cjs` or the default CommonJS package configuration. |

### Important Note

Node.js supports both CommonJS and ES Modules.

However, avoid mixing them unnecessarily in the same project because their loading systems and interoperability rules are different.

---

## 14. JSON Handling

### Definition

JSON stands for JavaScript Object Notation.

It is a lightweight text-based data format used to store and exchange structured data.

JSON is widely used in:

- REST APIs.
- Database communication.
- Configuration files.
- Frontend-backend communication.
- Data storage and transfer.

### JSON Syntax

Example:

```json
{
    "name": "Madhu",
    "age": 22,
    "branch": "EEE",
    "isDeveloper": true,
    "skills": ["JavaScript", "Node.js", "React"]
}
```

### Important JSON Rules

1. Data is represented using key-value pairs.
2. Keys must use double quotes.
3. String values must use double quotes.
4. JSON does not support comments.
5. JSON does not support functions.
6. JSON supports strings, numbers, booleans, null, arrays, and objects.

### 14.1 JSON.stringify()

`JSON.stringify()` converts a JavaScript value into a JSON string.

Example:

```javascript
const user = {
    name: "Madhu",
    age: 22
};

const jsonData = JSON.stringify(user);

console.log(jsonData);

console.log(typeof jsonData);
```

Output:

```text
{"name":"Madhu","age":22}
string
```

### 14.2 JSON.parse()

`JSON.parse()` converts a valid JSON string into a JavaScript value.

Example:

```javascript
const jsonData = '{"name":"Madhu","age":22}';

const user = JSON.parse(jsonData);

console.log(user.name);
console.log(user.age);
console.log(typeof user);
```

Output:

```text
Madhu
22
object
```

### 14.3 Handling JSON Errors

Invalid JSON can cause `JSON.parse()` to throw a SyntaxError.

Example:

```javascript
const jsonData = '{"name":"Madhu",}';

try {
    const user = JSON.parse(jsonData);

    console.log(user);
} catch (error) {
    console.log("Invalid JSON:", error.message);
}
```

### 14.4 JSON in Node.js APIs

A backend API commonly receives JSON data from the frontend.

Example request body:

```json
{
    "name": "Madhu",
    "email": "madhu@example.com"
}
```

In Express.js, JSON request bodies can be parsed using:

```javascript
app.use(express.json());
```

Then:

```javascript
app.post("/users", (req, res) => {
    const { name, email } = req.body;

    res.json({
        message: "User received",
        name,
        email
    });
});
```

### 14.5 JSON vs JavaScript Object

| JSON | JavaScript Object |
|---|---|
| Text-based data format. | JavaScript data structure. |
| Keys must use double quotes. | Keys can often be unquoted when valid identifiers. |
| Does not support functions. | Can contain methods. |
| Used for data exchange. | Used for application logic and data manipulation. |
| Parsed using `JSON.parse()`. | Converted to JSON using `JSON.stringify()`. |

---

# 15. Practical Project: User Management Using Core JavaScript

This mini project combines several concepts from this module.

### Project Structure

```text
node-module-2/
│
├── app.js
├── user.js
└── package.json
```

### user.js

```javascript
const users = [];

function addUser({ name, email, age }) {
    const user = {
        id: users.length + 1,
        name,
        email,
        age
    };

    users.push(user);

    return user;
}

function getUsers() {
    return [...users];
}

function findUser(id) {
    return users.find(user => user.id === id);
}

module.exports = {
    addUser,
    getUsers,
    findUser
};
```

### app.js

```javascript
const { addUser, getUsers, findUser } = require("./user");

async function main() {
    try {
        const user1 = addUser({
            name: "Madhu",
            email: "madhu@example.com",
            age: 22
        });

        const user2 = addUser({
            name: "Rahul",
            email: "rahul@example.com",
            age: 23
        });

        console.log("Added User:", user1);

        console.log("All Users:", getUsers());

        console.log("Find User:", findUser(2));

        const jsonData = JSON.stringify(getUsers());

        console.log("JSON Data:", jsonData);

    } catch (error) {
        console.error("Error:", error.message);
    }
}

main();
```

### Run the Project

```bash
node app.js
```

### Concepts Used

| Concept | Where Used |
|---|---|
| const | Declaring variables. |
| Functions | `addUser()`, `getUsers()`. |
| Arrow functions | `find()`. |
| Arrays | Storing users. |
| Objects | Representing user records. |
| Destructuring | Extracting user properties and imported functions. |
| Spread | Returning a shallow copy of the array. |
| Template literals | Can be used for dynamic messages. |
| try/catch | Error handling. |
| CommonJS | Sharing functions between files. |
| JSON | Converting user data to JSON. |
| Async/await | Structuring the main async function. |

Note: This is an in-memory project. Data will be lost when the Node.js process stops. It does not yet use a database.

---

# 16. Important Interview Questions

### Q1. What is the difference between var, let, and const?

`var` is function-scoped, while `let` and `const` are block-scoped. `let` allows reassignment, whereas `const` does not allow reassignment.

### Q2. What is hoisting?

Hoisting is JavaScript's behavior of processing declarations before executing code in their scope. Variables declared with `var` are initialized with `undefined`, while `let` and `const` remain in the Temporal Dead Zone until initialized.

### Q3. What is the difference between a regular function and an arrow function?

Arrow functions have lexical `this`, do not have their own `arguments`, and cannot be used as constructors. Regular functions have their own `this` based on how they are called and can be constructors.

### Q4. What is destructuring?

Destructuring is a JavaScript feature that allows values from arrays or properties from objects to be extracted into variables.

### Q5. What is the difference between spread and rest operators?

Spread expands elements or properties, while rest collects multiple elements or properties into an array or object.

### Q6. What is a callback?

A callback is a function passed as an argument to another function and invoked by that function.

### Q7. What is callback hell?

Callback hell is deeply nested callback code that becomes difficult to read, maintain, and debug.

### Q8. What is a Promise?

A Promise represents the eventual completion or failure of an asynchronous operation. Its states are pending, fulfilled, and rejected.

### Q9. What is the difference between Promise and async/await?

Async/await is syntax built on Promises that allows asynchronous code to be written in a more readable, sequential style.

### Q10. Does await block the entire Node.js application?

No. Await pauses the execution of the surrounding async function while the Promise is pending. It does not block the entire JavaScript thread.

### Q11. What is try/catch?

It is a mechanism for handling exceptions in JavaScript. Code that may throw an exception is placed inside `try`, and errors are handled inside `catch`.

### Q12. What are modules in Node.js?

Modules are separate files or units of code that encapsulate functionality and allow code reuse.

### Q13. What is the difference between CommonJS and ES Modules?

CommonJS uses `require()` and `module.exports`, whereas ES Modules use `import` and `export`.

### Q14. Can Node.js use both CommonJS and ES Modules?

Yes. Node.js supports both systems, with `.cjs`, `.mjs`, and package configuration helping determine the module format.

### Q15. What is JSON?

JSON stands for JavaScript Object Notation. It is a text-based format used for storing and exchanging structured data.

### Q16. What is the difference between JSON.parse() and JSON.stringify()?

`JSON.parse()` converts a JSON string into a JavaScript value, whereas `JSON.stringify()` converts a JavaScript value into a JSON string.

### Q17. What is Promise.all()?

It takes an iterable of Promises and fulfills with an array of results when all input Promises fulfill. It rejects if an input Promise rejects.

### Q18. What is the difference between map() and filter()?

`map()` transforms every element and returns a new array. `filter()` returns a new array containing only the elements that satisfy a condition.

### Q19. What is reduce()?

`reduce()` processes array elements and combines them into a single accumulated result.

### Q20. What is shallow copying?

Shallow copying creates a new outer object or array, but nested objects and arrays are still referenced rather than independently copied.

---

# 17. Practical Tasks

Complete these tasks before moving to the next module.

- [ ] Declare variables using var, let, and const.
- [ ] Understand block scope and function scope.
- [ ] Create regular functions and arrow functions.
- [ ] Practice array methods: map, filter, find, reduce.
- [ ] Create objects and modify their properties.
- [ ] Practice array and object destructuring.
- [ ] Combine arrays using the spread operator.
- [ ] Collect function arguments using the rest operator.
- [ ] Create dynamic strings using template literals.
- [ ] Write synchronous and asynchronous callbacks.
- [ ] Create and consume Promises.
- [ ] Practice Promise.all(), Promise.allSettled(), Promise.race(), and Promise.any().
- [ ] Convert Promise-based code into async/await.
- [ ] Handle errors using try/catch.
- [ ] Create separate files using CommonJS.
- [ ] Create separate files using ES Modules.
- [ ] Convert JavaScript objects into JSON.
- [ ] Parse JSON strings into JavaScript objects.

---

# 18. Final Revision: What You Must Remember

1. `const` is preferred by default, and `let` is used when reassignment is required.
2. `var` is function-scoped, whereas `let` and `const` are block-scoped.
3. Arrow functions inherit `this` from their surrounding lexical scope.
4. Arrays store ordered collections of values.
5. Objects store data as key-value pairs.
6. Destructuring extracts values from arrays and objects.
7. Spread expands values, whereas rest collects values.
8. Template literals use backticks and `${}`.
9. Callbacks are functions passed to other functions.
10. Promises represent the eventual result of asynchronous operations.
11. Async/await provides cleaner syntax for working with Promises.
12. try/catch handles exceptions.
13. ES Modules use `import` and `export`.
14. CommonJS uses `require()` and `module.exports`.
15. JSON is a text-based data exchange format.
16. `JSON.stringify()` converts JavaScript values into JSON strings.
17. `JSON.parse()` converts JSON strings into JavaScript values.
18. `Promise.all()` is useful for running independent asynchronous operations concurrently.

---

**MODULE 2 COMPLETE — CORE JAVASCRIPT FOR NODE.JS**

Next Module: Node.js Core Modules and File System (fs).

