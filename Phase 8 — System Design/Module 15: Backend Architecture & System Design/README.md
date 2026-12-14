# Module 15: Backend Architecture & System Design

A comprehensive guide to designing, structuring, scaling, and maintaining production-ready backend systems using industry-standard architecture and engineering practices.

---

## Table of Contents

1. Introduction to Backend Architecture
2. Client-Server Architecture
3. Monolithic Architecture
4. Microservices Architecture
5. MVC Architecture
6. Layered Architecture
7. Monolith vs Microservices vs MVC vs Layered Architecture
8. Load Balancing
9. Horizontal vs Vertical Scaling
10. Database Scaling
11. Caching Strategies
12. Message Queues
13. Rate Limiting Strategies
14. Database Transactions
15. ACID Properties
16. CAP Theorem
17. Designing Scalable REST APIs
18. Production Backend Architecture
19. Industry Best Practices
20. Common System Design Problems
21. Interview Questions and Answers
22. Practical Assignments
23. Quick Revision Cheat Sheet
24. Module Completion Checklist

---

# 1. Introduction to Backend Architecture

## 1.1 What is Backend Architecture?

Backend architecture describes how the components of a backend application are organized, connected, and operated.

It defines:

- How client requests reach the server.
- How business logic is executed.
- How data is stored and retrieved.
- How different services communicate.
- How errors are handled.
- How the application scales when traffic increases.
- How the system maintains reliability and security.

A backend is not simply an Express server connected to MongoDB.

A production backend may contain:

- API servers
- Load balancers
- Databases
- Cache servers
- Message queues
- Authentication services
- Background workers
- Monitoring systems
- External services

## 1.2 Basic Backend Architecture

```text
              CLIENT
          (Browser / Mobile)
                  |
                  | HTTP Request
                  v
             BACKEND API
                  |
          +-------+-------+
          |               |
          v               v
     Business Logic    Authentication
          |
          v
       Database
          |
          v
       Response
          |
          v
         CLIENT
```

## 1.3 Why Does Architecture Matter?

Imagine building a simple student management application.

Initially:

- 100 users use the application.
- One backend server handles requests.
- One database stores student information.

After the application becomes popular:

- 100,000 users access it.
- Multiple requests arrive simultaneously.
- Database queries become slower.
- Server memory and CPU usage increase.
- Some requests start timing out.

Without proper architecture, the application may become unreliable.

Good architecture helps achieve:

| Goal | Meaning |
|---|---|
| Scalability | Handle increasing traffic and data |
| Maintainability | Make changes without breaking unrelated components |
| Reliability | Continue operating despite failures |
| Performance | Reduce response time |
| Security | Protect data and application resources |
| Availability | Keep the application accessible |
| Extensibility | Add new features without redesigning everything |

**Important:** Good architecture is not about using the maximum number of technologies. It is about choosing the simplest design that satisfies the application's requirements.

---

# 2. Client-Server Architecture

## 2.1 What is Client-Server Architecture?

Client-server architecture is a model in which clients request services or resources from servers.

The client is responsible for interacting with the user, while the server processes requests and provides responses.

Examples:

- Browser communicating with an Express backend.
- React application communicating with a Node.js API.
- Mobile application communicating with a backend server.

## 2.2 Architecture Diagram

```text
+------------------+
|      Client      |
|  React / Browser |
+------------------+
         |
         | HTTP Request
         v
+------------------+
|      Server      |
|   Node.js API    |
+------------------+
         |
         | Database Query
         v
+------------------+
|     Database     |
|    MongoDB       |
+------------------+
```

## 2.3 How It Works

1. The user performs an action in the frontend.
2. The client sends an HTTP request.
3. The server receives and validates the request.
4. The server executes business logic.
5. The server interacts with the database if required.
6. The server sends an HTTP response.
7. The client displays the result.

## 2.4 Practical Example: Node.js Server

```javascript
import express from "express";

const app = express();

app.use(express.json());

app.get("/api/students", (req, res) => {
  res.status(200).json({
    success: true,
    students: [
      { id: 1, name: "Rahul" },
      { id: 2, name: "Amit" }
    ]
  });
});

app.listen(3000, "0.0.0.0", () => {
  console.log("Server running on port 3000");
});
```

The browser or frontend application acts as the client, and Express acts as the server.

## 2.5 Advantages

- Separates frontend and backend responsibilities.
- Supports multiple types of clients.
- Centralizes business logic and data access.
- Makes application maintenance easier.

## 2.6 Disadvantages

- The server can become a bottleneck.
- Network communication introduces latency.
- Server failure can interrupt client operations.
- Security must be handled carefully at the communication boundary.

## 2.7 Stateless vs Stateful Servers

**Stateless server:**

A server does not depend on locally stored session information from previous requests. Each request contains the information needed to process it, or the server retrieves shared state from an external system.

Example: A request includes a JWT access token.

**Stateful server:**

The server maintains client-related state between requests.

Example: A session stored in server memory.

In distributed applications, stateless API servers are generally easier to scale horizontally. Stateful applications can also scale, but their session state must be shared or requests must be routed appropriately.

---

# 3. Monolithic Architecture

## 3.1 What is Monolithic Architecture?

A monolithic architecture is an application design in which the major application components are developed and deployed as one unit.

For example, an e-commerce backend may contain:

- User management
- Product management
- Orders
- Payments
- Inventory
- Notifications

In a monolithic application, these modules can all run inside one deployable backend application.

**Monolithic does not mean poorly structured code.** A monolith can have clean modules, separate services internally, and well-defined boundaries.

## 3.2 Architecture Diagram

```text
             CLIENT
                |
                v
       +-------------------+
       |   Backend Server  |
       |                   |
       |  +-------------+  |
       |  | User Module |  |
       |  +-------------+  |
       |  | Product     |  |
       |  | Module      |  |
       |  +-------------+  |
       |  | Order Module|  |
       |  +-------------+  |
       |  | Payment     |  |
       |  | Module      |  |
       |  +-------------+  |
       |  | Notification|  |
       |  +-------------+  |
       +-------------------+
                |
                v
             DATABASE
```

## 3.3 How It Works

Suppose a user places an order.

1. The client sends an order request.
2. The user module verifies the user.
3. The product module checks product information.
4. The order module creates the order.
5. The payment module processes payment.
6. The notification module sends confirmation.

All these modules execute within the same application deployment, even if their code is separated into different files and directories.

## 3.4 Practical Node.js Project Structure

```text
backend/
│
├── src/
│   ├── config/
│   │   └── database.js
│   │
│   ├── modules/
│   │   ├── users/
│   │   │   ├── user.controller.js
│   │   │   ├── user.service.js
│   │   │   ├── user.routes.js
│   │   │   └── user.model.js
│   │   │
│   │   ├── products/
│   │   │   ├── product.controller.js
│   │   │   ├── product.service.js
│   │   │   ├── product.routes.js
│   │   │   └── product.model.js
│   │   │
│   │   └── orders/
│   │       ├── order.controller.js
│   │       ├── order.service.js
│   │       ├── order.routes.js
│   │       └── order.model.js
│   │
│   ├── middleware/
│   ├── app.js
│   └── server.js
│
├── package.json
└── .env
```

This is a modular monolith: one deployable application with clearly separated internal modules.

## 3.5 Advantages

1. Simple to develop and understand initially.
2. Easy local development and debugging.
3. Internal function calls avoid network overhead.
4. Deployment is relatively straightforward.
5. Easier to manage transactions within one database.
6. Lower infrastructure complexity.

## 3.6 Disadvantages

1. Application size can grow significantly.
2. A failure in a critical shared component can affect the whole application.
3. Large deployments may require redeploying the entire application.
4. Different modules cannot be independently scaled without additional separation.
5. Poorly designed modules can become tightly coupled.

## 3.7 When Should You Use Monolithic Architecture?

Use it when:

- Building an MVP or startup product.
- Developing a college or portfolio project.
- Working with a small engineering team.
- The application has moderate complexity.
- Independent service deployment is not yet necessary.

**Industry insight:** Many successful production systems start as monoliths. A well-designed modular monolith is often a better starting point than premature microservices.

---

# 4. Microservices Architecture

## 4.1 What is Microservices Architecture?

Microservices architecture divides an application into multiple independently deployable services.

Each service is responsible for a specific business capability.

For example, an e-commerce application may contain:

- User Service
- Product Service
- Order Service
- Payment Service
- Notification Service
- Inventory Service

Each service can be developed, deployed, monitored, and scaled independently.

## 4.2 Architecture Diagram

```text
                  CLIENT
                     |
                     v
               API GATEWAY
                     |
        +------------+------------+
        |            |            |
        v            v            v
   USER SERVICE  PRODUCT SERVICE  ORDER SERVICE
        |            |            |
        v            v            v
    USER DB       PRODUCT DB     ORDER DB
                                   |
                                   v
                             PAYMENT SERVICE
                                   |
                                   v
                               PAYMENT DB
                                   |
                                   v
                           NOTIFICATION SERVICE
```

The diagram is simplified. In a real system, services may communicate through synchronous HTTP/gRPC calls or asynchronous messages through a broker.

## 4.3 Core Characteristics

### 1. Independent Deployment

The payment service can be updated without deploying the product service, provided service contracts remain compatible.

### 2. Independent Scaling

If product searches receive heavy traffic, the product service can have more instances without increasing every other service.

### 3. Business Capability Separation

Each service owns a defined business responsibility.

### 4. Service Communication

Services communicate using:

- HTTP/REST
- gRPC
- Message brokers
- Event-driven messaging

### 5. Data Ownership

A service should own its business data.

For example:

- User service owns user data.
- Order service owns order data.
- Payment service owns payment records.

Other services should access that information through well-defined interfaces or published events rather than directly modifying another service's database tables.

## 4.4 Synchronous Communication

One service directly requests information from another service and waits for a response.

Example:

```text
Order Service
      |
      | HTTP Request
      v
Payment Service
      |
      | HTTP Response
      v
Order Service
```

Node.js example:

```javascript
const response = await fetch(
  "http://payment-service:4000/api/payments",
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      orderId: "ORD123",
      amount: 1500
    })
  }
);

const payment = await response.json();
```

Production services must also handle timeouts, retries, authentication, and duplicate requests.

## 4.5 Asynchronous Communication

A service publishes an event or message without waiting for another service to finish processing it.

Example:

```text
              ORDER SERVICE
                    |
                    | OrderCreated Event
                    v
                MESSAGE QUEUE
                    |
             +------+------+
             |             |
             v             v
       PAYMENT WORKER  NOTIFICATION WORKER
```

The order service can publish an `OrderCreated` event. Separate consumers can process payment-related workflows or notifications.

## 4.6 Database Per Service

A common microservices principle is that each service owns its own data store or data boundary.

```text
User Service       -> User Database
Product Service    -> Product Database
Order Service      -> Order Database
Payment Service    -> Payment Database
```

This reduces direct database coupling.

However, it introduces challenges:

- Data duplication.
- Eventual consistency.
- Cross-service queries.
- Distributed transaction management.
- More operational complexity.

## 4.7 Advantages

- Independent deployment.
- Independent scaling.
- Better business-domain separation.
- Teams can work on different services.
- Fault isolation can improve when designed correctly.
- Different services can use different technologies where justified.

## 4.8 Disadvantages

- Network communication adds latency.
- Debugging distributed requests is harder.
- Service failures can affect dependent services.
- Deployment and monitoring become more complex.
- Data consistency is harder.
- Infrastructure costs can increase.
- Requires careful service discovery, security, and observability.

## 4.9 Important Microservices Concepts

| Concept | Explanation |
|---|---|
| API Gateway | Entry point that routes client requests to services |
| Service Discovery | Mechanism for finding available service instances |
| Circuit Breaker | Stops repeated calls to an unhealthy dependency temporarily |
| Service Registry | Stores information about service instances |
| Distributed Tracing | Tracks a request across multiple services |
| Event-Driven Architecture | Services communicate through events |
| Saga Pattern | Coordinates multi-service business transactions |
| Idempotency | Repeated processing of the same operation does not create unintended duplicate effects |

## 4.10 When Should You Use Microservices?

Consider microservices when:

- The application has multiple independent business domains.
- Different teams need independent deployment.
- Certain components have very different scaling requirements.
- The system has grown beyond what a single deployment unit can manage.
- The organization can support distributed-system operations.

Do not adopt microservices just because a company uses them. They solve specific organizational and technical problems, but introduce significant complexity.

---

# 5. MVC Architecture

## 5.1 What is MVC?

MVC stands for:

- Model
- View
- Controller

MVC is a software architectural pattern that separates application responsibilities.

### Model

Responsible for data and domain-related operations.

Examples:

- User model
- Product model
- Order model

### View

Responsible for presenting information to the user.

In a traditional server-rendered application, the view generates HTML.

In a separate React frontend, React acts as the presentation layer, while the backend provides APIs.

### Controller

Receives incoming requests, coordinates application operations, and returns responses.

## 5.2 MVC Diagram

```text
           USER
             |
             v
           VIEW
             |
             v
         CONTROLLER
             |
             v
           MODEL
             |
             v
          DATABASE
```

The controller receives input and interacts with the model. The resulting data is returned to the view or serialized as an API response.

## 5.3 MVC in Express.js

Project structure:

```text
src/
│
├── models/
│   └── user.model.js
│
├── controllers/
│   └── user.controller.js
│
├── routes/
│   └── user.routes.js
│
└── app.js
```

### Model

```javascript
import mongoose from "mongoose";

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true
  },

  email: {
    type: String,
    required: true,
    unique: true
  }
});

export default mongoose.model("User", userSchema);
```

### Controller

```javascript
import User from "../models/user.model.js";

export const getUsers = async (req, res, next) => {
  try {
    const users = await User.find();

    res.status(200).json({
      success: true,
      data: users
    });
  } catch (error) {
    next(error);
  }
};
```

### Route

```javascript
import express from "express";
import { getUsers } from "../controllers/user.controller.js";

const router = express.Router();

router.get("/", getUsers);

export default router;
```

### App

```javascript
import express from "express";
import userRoutes from "./routes/user.routes.js";

const app = express();

app.use(express.json());

app.use("/api/users", userRoutes);

export default app;
```

## 5.4 Advantages

- Separates responsibilities.
- Improves code organization.
- Makes testing easier.
- Helps multiple developers work on separate components.
- Reduces the mixing of database and request-handling code.

## 5.5 Disadvantages

- Controllers can become too large.
- Business logic may accidentally become mixed with HTTP handling.
- MVC alone does not define every layer required in a large application.

**Industry recommendation:** In larger Node.js applications, use controllers for HTTP handling, services for business logic, and repositories or models for data access.

---

# 6. Layered Architecture

## 6.1 What is Layered Architecture?

Layered architecture organizes an application into logical layers, where each layer has a defined responsibility.

A common backend implementation contains:

1. Presentation Layer
2. Controller Layer
3. Service Layer
4. Repository/Data Access Layer
5. Database Layer

## 6.2 Architecture Diagram

```text
             CLIENT
                |
                v
       PRESENTATION LAYER
          (API Routes)
                |
                v
        CONTROLLER LAYER
       (Request Handling)
                |
                v
          SERVICE LAYER
         (Business Logic)
                |
                v
        REPOSITORY LAYER
         (Data Access)
                |
                v
            DATABASE
```

## 6.3 Responsibility of Each Layer

### 1. Presentation Layer

Handles incoming requests and routes them to appropriate controllers.

### 2. Controller Layer

- Reads request parameters.
- Receives validated input.
- Calls services.
- Returns HTTP responses.

Controllers should not contain large amounts of business logic.

### 3. Service Layer

Contains business rules.

Examples:

- Check whether a user can place an order.
- Calculate the final order amount.
- Verify inventory availability.
- Apply discounts.

### 4. Repository Layer

Handles database access.

Examples:

- Find a user.
- Save an order.
- Update inventory.
- Retrieve payment records.

### 5. Database Layer

Stores persistent application data.

## 6.4 Practical Node.js Example

Project structure:

```text
src/
│
├── controllers/
│   └── user.controller.js
│
├── services/
│   └── user.service.js
│
├── repositories/
│   └── user.repository.js
│
├── models/
│   └── user.model.js
│
├── routes/
│   └── user.routes.js
│
└── app.js
```

### Repository

```javascript
import User from "../models/user.model.js";

export const findAllUsers = () => {
  return User.find().lean();
};

export const findUserByEmail = (email) => {
  return User.findOne({ email });
};

export const createUser = (userData) => {
  return User.create(userData);
};
```

### Service

```javascript
import * as userRepository from "../repositories/user.repository.js";

export const registerUser = async (userData) => {
  const existingUser = await userRepository.findUserByEmail(
    userData.email
  );

  if (existingUser) {
    throw new Error("User already exists");
  }

  const user = await userRepository.createUser(userData);

  return user;
};

export const getAllUsers = async () => {
  return userRepository.findAllUsers();
};
```

### Controller

```javascript
import * as userService from "../services/user.service.js";

export const register = async (req, res, next) => {
  try {
    const user = await userService.registerUser(req.body);

    res.status(201).json({
      success: true,
      data: user
    });
  } catch (error) {
    next(error);
  }
};

export const getUsers = async (req, res, next) => {
  try {
    const users = await userService.getAllUsers();

    res.status(200).json({
      success: true,
      data: users
    });
  } catch (error) {
    next(error);
  }
};
```

### Route

```javascript
import express from "express";
import {
  register,
  getUsers
} from "../controllers/user.controller.js";

const router = express.Router();

router.post("/", register);
router.get("/", getUsers);

export default router;
```

## 6.5 Why Use a Service Layer?

Without a service layer, business logic often gets placed inside controllers.

This creates problems:

- Controllers become difficult to maintain.
- Business logic cannot be easily reused.
- Unit testing becomes harder.
- Database operations and HTTP concerns become tightly coupled.

With a service layer, the same business operation can be reused by:

- REST APIs
- Background jobs
- Scheduled tasks
- Message queue consumers

**Important distinction:** MVC and layered architecture are not competitors. MVC describes a separation of model, view, and controller responsibilities. Layered architecture describes how responsibilities are separated into application layers. A Node.js project can use both.

---

# 7. Architecture Comparison

| Architecture | Main Purpose | Typical Usage |
|---|---|---|
| Client-Server | Separates requesters and providers | Web and mobile applications |
| Monolithic | One deployable application | Startups, MVPs, modular monoliths |
| Microservices | Independently deployable services | Large distributed systems |
| MVC | Separates model, view, controller | Web applications |
| Layered | Separates responsibilities into layers | Maintainable backend applications |

A common production design can combine these patterns:

```text
                 CLIENT
                    |
                    v
               API GATEWAY
                    |
                    v
          MODULAR MONOLITH SERVICE
                    |
       +------------+------------+
       |            |            |
       v            v            v
    ROUTES      CONTROLLERS    MIDDLEWARE
                    |
                    v
                 SERVICES
                    |
                    v
               REPOSITORIES
                    |
                    v
                DATABASE
```

The architecture pattern should be selected based on business requirements, team size, deployment needs, and operational complexity.

---

# 8. Load Balancing

## 8.1 What is Load Balancing?

Load balancing is the process of distributing incoming network requests across multiple servers or application instances.

It prevents a single server from receiving all incoming traffic.

## 8.2 Why Is Load Balancing Needed?

Suppose one backend server can comfortably handle 1,000 concurrent requests under a particular workload.

If 10,000 users access the application simultaneously, a single server may become overloaded.

Instead of relying on one server, we can run multiple instances.

## 8.3 Architecture Diagram

```text
                 CLIENTS
                    |
                    v
              LOAD BALANCER
                    |
          +---------+---------+
          |         |         |
          v         v         v
       SERVER 1  SERVER 2  SERVER 3
          |         |         |
          +---------+---------+
                    |
                    v
                DATABASE
```

The load balancer selects an appropriate server for each incoming request.

## 8.4 Common Load Balancing Algorithms

### 1. Round Robin

Requests are distributed sequentially across servers.

```text
Request 1 -> Server A
Request 2 -> Server B
Request 3 -> Server C
Request 4 -> Server A
```

Best for: Servers with similar capacity and reasonably similar request workloads.

### 2. Weighted Round Robin

Servers receive traffic based on assigned weights.

Example:

```text
Server A: Weight 5
Server B: Weight 3
Server C: Weight 2
```

Server A receives approximately 50% of eligible traffic, Server B 30%, and Server C 20%.

### 3. Least Connections

Routes requests to the server with the fewest active connections.

Useful when requests have different processing durations.

### 4. IP Hash

Uses the client's IP address to determine the destination server.

Can help maintain consistent routing, but does not guarantee reliable session management and can produce uneven distribution.

### 5. Least Response Time

Considers server response time and, depending on the implementation, connection load.

Useful for routing traffic toward healthier, faster servers.

## 8.5 Health Checks

A load balancer should avoid sending traffic to unhealthy instances.

A health endpoint may return:

```javascript
app.get("/health", (req, res) => {
  res.status(200).json({
    status: "healthy"
  });
});
```

For production, distinguish:

- **Liveness:** Is the application process alive?
- **Readiness:** Is the application ready to receive traffic?

A process may be alive but not ready because its database connection is unavailable.

## 8.6 Reverse Proxy vs Load Balancer

A reverse proxy receives client requests and forwards them to backend servers.

A load balancer distributes requests among multiple backend instances.

A reverse proxy can also perform load balancing.

Common technologies include:

- Nginx
- HAProxy
- AWS Application Load Balancer
- Cloudflare

## 8.7 Sticky Sessions

Sticky sessions attempt to route requests from the same client to the same server.

They may be useful when an application depends on local session state.

However, a better approach for horizontally scaled applications is often to store session information in shared storage such as Redis.

This reduces dependence on a particular server instance.

---

# 9. Horizontal vs Vertical Scaling

## 9.1 What is Scalability?

Scalability is a system's ability to handle increased workloads by adding resources or improving existing resources.

Two major approaches are horizontal and vertical scaling.

## 9.2 Vertical Scaling

Vertical scaling means increasing the resources of an existing server.

For example:

```text
Before:

2 CPU Cores
4 GB RAM

After:

8 CPU Cores
32 GB RAM
```

The application continues running on a more powerful machine.

### Advantages

- Relatively simple to implement.
- No need to distribute application instances.
- Can improve performance quickly.
- Some applications benefit significantly from larger machines.

### Disadvantages

- Hardware capacity has limits.
- More powerful machines can become expensive.
- A single server remains a potential failure point.
- Upgrades may require downtime depending on the environment.

## 9.3 Horizontal Scaling

Horizontal scaling means adding more server instances instead of making one server more powerful.

```text
Before:

      SERVER 1

After:

   SERVER 1
   SERVER 2
   SERVER 3
   SERVER 4
```

A load balancer distributes requests across the instances.

### Advantages

- Can support larger workloads.
- Better fault isolation when designed properly.
- Instances can be added or removed dynamically.
- Suitable for distributed cloud environments.

### Disadvantages

- Requires load balancing.
- Shared state must be handled carefully.
- Distributed communication introduces complexity.
- Database and cache systems must also support the workload.

## 9.4 Comparison

| Feature | Vertical Scaling | Horizontal Scaling |
|---|---|---|
| Method | Increase machine resources | Add more machines |
| Complexity | Usually lower | Usually higher |
| Capacity | Limited by machine size | Can expand across instances |
| Failure isolation | Limited for one machine | Better with multiple independent instances |
| Cost | Larger machines may be expensive | More instances may be economical |
| Architecture | Often simpler | Requires distributed-system design |

## 9.5 How to Scale a Node.js Application Horizontally

1. Make the API server stateless where practical.
2. Move shared sessions to Redis or another shared store.
3. Store files in shared object storage instead of local server disks.
4. Use a shared database.
5. Put a load balancer in front of multiple instances.
6. Add health checks and monitoring.
7. Handle graceful shutdown during deployments.

**Industry insight:** Scaling the API server is not enough if the database is already the bottleneck.

---

# 10. Database Scaling

## 10.1 What is Database Scaling?

Database scaling means improving the database's ability to handle increasing:

- Read requests
- Write requests
- Storage requirements
- Concurrent connections
- Data processing workloads

The database often becomes a bottleneck as application traffic increases.

## 10.2 Database Indexing

An index is a data structure that helps a database find records without scanning every document or row.

Example in MongoDB:

```javascript
db.users.createIndex({ email: 1 });
```

This creates an ascending index on the email field.

Without a suitable index, the database may need to scan many records to find a matching email.

### Benefits

- Faster lookups.
- Faster filtering and sorting when the index supports the query.
- Improved query performance.

### Trade-offs

- Requires additional storage.
- Inserts and updates may become more expensive.
- Too many indexes increase maintenance overhead.

**Important:** Indexes should be designed around actual query patterns, not added blindly to every field.

## 10.3 Read Replication

Read replication uses additional database instances to serve read queries.

```text
             APPLICATION
                  |
                  v
              PRIMARY DB
                  |
           Replication Stream
             /          \
            v            v
       REPLICA 1     REPLICA 2
        (Reads)       (Reads)
```

A primary database generally handles writes, while replicas can serve selected reads.

Benefits:

- Distributes read workload.
- Can improve read availability.
- Allows read traffic to scale separately.

Challenges:

- Replication lag.
- Stale reads.
- Additional infrastructure.
- Failover management.

For example, immediately after a user updates their profile, a read from a lagging replica may return the previous profile data.

## 10.4 Sharding

Sharding means distributing data across multiple database partitions or servers.

Each shard stores a portion of the overall dataset.

Example:

```text
             USERS DATABASE
                    |
             SHARDING LOGIC
                    |
          +---------+---------+
          |         |         |
          v         v         v
       SHARD 1   SHARD 2   SHARD 3
       Users     Users     Users
       A-H       I-P       Q-Z
```

This example illustrates range-based partitioning. Actual shard placement is usually based on a shard key.

### Common Sharding Strategies

**1. Range-based sharding**

Records are divided according to ranges of a selected key.

Example: User IDs 1–10000 go to one shard, and 10001–20000 go to another.

Risk: Uneven data distribution if some ranges receive significantly more traffic.

**2. Hash-based sharding**

A hash function determines which shard stores a record.

This can distribute data more evenly, depending on the key and hashing strategy.

**3. Geographic sharding**

Data is distributed based on geographic regions.

Example: European users and Asian users may be stored in different regional data partitions, subject to legal and operational requirements.

### Challenges of Sharding

- Choosing the right shard key.
- Rebalancing data.
- Cross-shard queries.
- Distributed transactions.
- Operational complexity.

## 10.5 Database Connection Pooling

Opening a new database connection for every request is expensive.

Connection pooling maintains a reusable set of database connections.

```text
           APPLICATION
                 |
                 v
          CONNECTION POOL
          /      |      \
         v       v       v
       DB 1    DB 2     DB 3
```

Benefits:

- Reduces connection creation overhead.
- Controls the number of active connections.
- Improves resource utilization.

Example with MongoDB:

```javascript
import mongoose from "mongoose";

await mongoose.connect(process.env.MONGO_URI, {
  maxPoolSize: 20
});
```

The appropriate pool size depends on workload, database capacity, number of application instances, and driver behavior.

If 10 backend instances each allow 100 database connections, the system could potentially create 1,000 connections. Capacity planning must account for the total across instances.

## 10.6 Database Scaling Strategies Summary

| Strategy | Purpose |
|---|---|
| Indexing | Improve query performance |
| Read Replication | Distribute read workload |
| Sharding | Distribute data across servers |
| Connection Pooling | Reuse database connections |
| Query Optimization | Reduce unnecessary database work |
| Partitioning | Divide large datasets into manageable sections |
| Archiving | Move old data out of frequently accessed storage |

---

# 11. Caching Strategies

## 11.1 What is Caching?

Caching is the process of temporarily storing frequently accessed data so that future requests can retrieve it faster.

Instead of querying the database every time, the application checks whether the required data is already available in the cache.

## 11.2 Why Is Caching Important?

Suppose an API receives 10,000 requests for the same product information.

Without caching:

```text
10,000 Requests
       |
       v
   Database
```

With caching:

```text
10,000 Requests
       |
       v
      Cache
       |
       +---- Cache Hit: Return Data
       |
       +---- Cache Miss: Query Database
```

Caching can reduce:

- Database load.
- Response latency.
- Repeated computation.
- Infrastructure costs.

## 11.3 Cache Hit and Cache Miss

**Cache Hit:** Requested data is found in the cache.

**Cache Miss:** Requested data is not found, so the application must retrieve it from another source, usually the database.

## 11.4 Common Caching Strategies

### 1. Cache-Aside

The application checks the cache first.

If the data is unavailable, it queries the database and then stores the result in the cache.

Flow:

```text
       APPLICATION
             |
             v
        CHECK CACHE
          /     \
       HIT       MISS
        |          |
        v          v
      RETURN    DATABASE
                   |
                   v
               UPDATE CACHE
                   |
                   v
                 RETURN
```

Node.js example using Redis:

```javascript
import { createClient } from "redis";

const redis = createClient({
  url: process.env.REDIS_URL
});

await redis.connect();

async function getProduct(productId) {
  const cacheKey = `product:${productId}`;

  const cachedProduct = await redis.get(cacheKey);

  if (cachedProduct) {
    return JSON.parse(cachedProduct);
  }

  const product = await Product.findById(productId).lean();

  if (!product) {
    return null;
  }

  await redis.set(cacheKey, JSON.stringify(product), {
    EX: 300
  });

  return product;
}
```

The cached value expires after 300 seconds.

### 2. Read-Through Cache

The application requests data through a caching layer.

If the data is missing, the cache system itself retrieves it from the underlying data store and populates the cache.

### 3. Write-Through Cache

When the application writes data, the cache and underlying data store are updated together through the caching mechanism.

This helps keep cached data current, but can increase write latency.

### 4. Write-Behind / Write-Back Cache

The application writes to the cache first, and the cache system writes to the database later.

Advantages:

- Can reduce immediate write latency.
- Can batch database writes.

Risks:

- Data may be lost if the cache fails before persistence.
- Requires reliable retry and recovery mechanisms.
- Not appropriate for every type of business data.

### 5. Time-Based Expiration (TTL)

Cached data expires after a specified duration.

Example:

```javascript
await redis.set("homepage:products", JSON.stringify(products), {
  EX: 600
});
```

The data expires after 600 seconds.

## 11.5 Cache Invalidation

Cache invalidation means removing or updating cached data when the original data changes.

Example:

```javascript
await Product.findByIdAndUpdate(productId, updateData);

await redis.del(`product:${productId}`);
```

The next request loads fresh data from the database.

Cache invalidation is difficult because cached data can become stale.

Common techniques:

- TTL expiration.
- Delete cache after successful database updates.
- Update the cache after database updates.
- Versioned cache keys.
- Event-driven invalidation.

## 11.6 Cache Stampede

A cache stampede occurs when a popular cache entry expires and many requests simultaneously attempt to reload the same data from the database.

Possible solutions:

- Request coalescing.
- Distributed locks where appropriate.
- Randomized TTLs.
- Background cache refresh.
- Stale-while-revalidate strategies.

## 11.7 Common Caching Layers

| Cache Layer | Example |
|---|---|
| Browser Cache | Static assets and HTTP caching |
| CDN Cache | Images, CSS, JavaScript |
| Application Cache | In-memory cache |
| Distributed Cache | Redis |
| Database Cache | Database-managed internal caching |

### Redis vs In-Memory Cache

| Feature | In-Memory Cache | Redis |
|---|---|---|
| Storage | Application process memory | Separate Redis server |
| Sharing | Usually limited to one process | Shared across application instances |
| Persistence | Usually temporary | Configurable |
| Network | No network call | Network communication |
| Scaling | Difficult across instances | Designed for shared access |

**Industry recommendation:** Cache frequently accessed data that is expensive to retrieve or compute. Do not cache everything.

---

# 12. Message Queues

## 12.1 What is a Message Queue?

A message queue is a system that stores messages until consumers process them.

It allows services to communicate asynchronously.

Instead of waiting for a task to finish, the application can place a message into a queue and continue processing other work.

## 12.2 Why Are Message Queues Needed?

Consider an event ticket booking system.

When a user books a ticket, the backend may need to:

- Create the booking.
- Verify payment.
- Send an email.
- Generate a PDF ticket.
- Send a notification.
- Update analytics.

Sending an email and generating a PDF can take additional time.

If everything happens synchronously, the booking request may become slow.

A queue allows suitable tasks to run in background workers.

## 12.3 Architecture Diagram

```text
              CLIENT
                 |
                 v
             API SERVER
                 |
                 v
            CREATE ORDER
                 |
                 v
            MESSAGE QUEUE
             /         \
            v           v
       EMAIL WORKER  PDF WORKER
            |           |
            v           v
        SEND EMAIL  GENERATE PDF
```

## 12.4 Important Components

| Component | Responsibility |
|---|---|
| Producer | Creates and publishes messages |
| Queue / Broker | Stores and delivers messages |
| Consumer | Receives and processes messages |
| Worker | Executes background tasks |
| Acknowledgment | Confirms successful processing |
| Dead-Letter Queue | Holds messages that cannot be processed successfully |

## 12.5 Example with BullMQ and Redis

BullMQ is a Node.js queue library that uses Redis.

Install:

```bash
npm install bullmq ioredis
```

### Queue Producer

```javascript
import { Queue } from "bullmq";

const connection = {
  host: "127.0.0.1",
  port: 6379
};

const emailQueue = new Queue("email-queue", {
  connection
});

await emailQueue.add("send-welcome-email", {
  email: "user@example.com",
  name: "Rahul"
});
```

### Worker

```javascript
import { Worker } from "bullmq";

const connection = {
  host: "127.0.0.1",
  port: 6379
};

const emailWorker = new Worker(
  "email-queue",
  async (job) => {
    console.log("Processing:", job.name);

    const { email, name } = job.data;

    // Call your email service here.
    console.log(`Sending welcome email to ${name}: ${email}`);
  },
  {
    connection
  }
);

emailWorker.on("completed", (job) => {
  console.log(`Job ${job.id} completed`);
});

emailWorker.on("failed", (job, error) => {
  console.error(`Job ${job?.id} failed:`, error);
});
```

This is a simplified example. Production workers need appropriate retry policies, concurrency settings, monitoring, and graceful shutdown.

## 12.6 Important Queue Concepts

### Retry

A failed job can be attempted again.

```javascript
await emailQueue.add(
  "send-email",
  { email: "user@example.com" },
  {
    attempts: 3,
    backoff: {
      type: "exponential",
      delay: 1000
    }
  }
);
```

Exponential backoff increases the waiting time between retries.

### Dead-Letter Queue

A message that repeatedly fails can be moved to a separate queue for inspection or later recovery.

### Acknowledgment

The consumer acknowledges a message after processing it successfully.

If a consumer fails before acknowledging the message, the broker may deliver it again depending on the queue system and configuration.

### Idempotent Consumer

A consumer should be designed to handle duplicate message delivery safely.

Example: Before issuing a refund, check whether the refund operation has already been processed using a unique transaction identifier.

### Delivery Guarantees

- **At-most-once:** A message is delivered zero or one time; it may be lost.
- **At-least-once:** A message may be delivered multiple times; consumers must handle duplicates.
- **Exactly-once:** Strong processing guarantees are difficult to achieve across distributed systems. Systems generally implement effectively-once business outcomes using transactions, deduplication, and idempotency.

## 12.7 Common Message Queue Technologies

| Technology | Common Usage |
|---|---|
| RabbitMQ | General-purpose message broker |
| Apache Kafka | Distributed event streaming |
| Redis + BullMQ | Node.js background jobs |
| AWS SQS | Managed message queuing |
| Google Cloud Pub/Sub | Managed messaging and event distribution |

**Queue vs Event Streaming:** A traditional task queue distributes work to consumers. An event-streaming platform such as Kafka stores ordered event streams that consumers can independently read and process.

---

# 13. Rate Limiting Strategies

## 13.1 What is Rate Limiting?

Rate limiting controls how many requests a client can make within a defined period.

Example:

A user can make a maximum of 100 API requests per minute.

If the user exceeds this limit, the server rejects additional requests temporarily.

## 13.2 Why Is Rate Limiting Important?

- Prevents API abuse.
- Reduces excessive resource consumption.
- Protects authentication endpoints.
- Helps mitigate certain denial-of-service patterns.
- Provides fair resource usage.
- Controls usage costs.

Rate limiting is not a complete DDoS defense. Network-level protection, WAFs, and infrastructure controls may also be necessary.

## 13.3 Fixed Window Algorithm

Divides time into fixed intervals.

Example:

```text
10:00:00 - 10:01:00
Maximum: 100 requests
```

At the start of the next minute, the counter resets.

Advantages:

- Simple implementation.
- Low memory requirements.

Disadvantage:

A client may make 100 requests at the end of one window and another 100 immediately after the next window starts.

This creates a burst near the boundary.

## 13.4 Sliding Window Log

Stores timestamps of requests.

For every new request:

1. Remove timestamps outside the allowed time window.
2. Count the remaining requests.
3. Allow the request if the count is below the limit.
4. Otherwise reject it.

Advantages:

- Accurate sliding time window.

Disadvantages:

- Stores many timestamps.
- Can consume significant memory.

## 13.5 Sliding Window Counter

Uses counters from adjacent fixed windows to estimate the number of requests in the current sliding period.

Advantages:

- More memory-efficient than storing every request timestamp.
- Reduces fixed-window boundary problems.

## 13.6 Token Bucket Algorithm

A bucket contains tokens.

Each request consumes one token.

Tokens are replenished at a defined rate until the bucket reaches its maximum capacity.

Example:

```text
Bucket Capacity: 10 Tokens
Refill Rate: 1 Token / Second
Request Cost: 1 Token
```

A user can make a burst of up to 10 requests, but sustained usage is limited by the refill rate.

Useful for APIs that permit short bursts of traffic.

## 13.7 Leaky Bucket Algorithm

Requests enter a bucket and are processed at a controlled rate.

If the bucket becomes full, additional requests are rejected or delayed, depending on the implementation.

Useful for smoothing incoming traffic.

## 13.8 Comparison

| Algorithm | Main Advantage | Limitation |
|---|---|---|
| Fixed Window | Simple | Boundary bursts |
| Sliding Window Log | Accurate | Memory overhead |
| Sliding Window Counter | Efficient approximation | More complex |
| Token Bucket | Allows controlled bursts | Requires token tracking |
| Leaky Bucket | Smooth processing rate | May add waiting or reject bursts |

## 13.9 Express Rate Limiting Example

Install:

```bash
npm install express-rate-limit
```

Implementation:

```javascript
import rateLimit from "express-rate-limit";

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 5,
  standardHeaders: "draft-8",
  legacyHeaders: false,
  message: {
    success: false,
    message: "Too many login attempts. Try again later."
  }
});

app.use("/api/auth/login", loginLimiter);
```

This limits login requests to five per 15-minute window for each client key as determined by the limiter's configuration.

For multiple backend instances, use a shared store such as Redis so counters are not isolated inside each process.

**Important production considerations:**

- Configure trusted proxies correctly before relying on client IP addresses.
- Use different limits for login, registration, search, and public APIs.
- Consider limits by user ID, API key, IP address, or tenant.
- Return HTTP `429 Too Many Requests`.
- Include `Retry-After` when appropriate.
- Never rely only on IP-based limiting when clients share NAT or proxy addresses.

---

# 14. Database Transactions

## 14.1 What is a Database Transaction?

A database transaction is a group of database operations treated as one logical unit.

The transaction either completes successfully or is rolled back according to the database's transaction rules.

## 14.2 Why Are Transactions Important?

Imagine a banking application.

Account A has ₹5,000.

Account B has ₹2,000.

A user transfers ₹1,000 from Account A to Account B.

Two operations are required:

1. Deduct ₹1,000 from Account A.
2. Add ₹1,000 to Account B.

What happens if the first operation succeeds but the second fails?

Account A now has ₹4,000, but Account B still has ₹2,000.

The money has effectively disappeared from the system's recorded balances.

A transaction ensures the related database operations succeed or fail together.

## 14.3 Transaction Flow

```text
       BEGIN TRANSACTION
               |
               v
       DEDUCT FROM ACCOUNT A
               |
               v
        ADD TO ACCOUNT B
               |
          +----+----+
          |         |
        SUCCESS    FAILURE
          |         |
          v         v
        COMMIT    ROLLBACK
          |         |
          v         v
       SAVE DATA  UNDO CHANGES
```

## 14.4 Important Transaction Commands

| Command | Meaning |
|---|---|
| BEGIN | Start a transaction |
| COMMIT | Permanently apply the transaction's changes |
| ROLLBACK | Undo uncommitted changes |
| SAVEPOINT | Create a point inside a transaction to which a partial rollback can occur |

## 14.5 SQL Transaction Example

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE id = 1;

UPDATE accounts
SET balance = balance + 1000
WHERE id = 2;

COMMIT;
```

If a required operation fails, the application should roll back the transaction rather than commit an incomplete transfer.

A production implementation must also verify that the source account has sufficient balance and that the expected rows were actually updated.

## 14.6 MongoDB Transactions

MongoDB supports multi-document transactions on supported deployments, including replica sets and sharded clusters.

Example using Mongoose:

```javascript
import mongoose from "mongoose";

async function transferMoney(fromId, toId, amount) {
  const session = await mongoose.startSession();

  try {
    await session.withTransaction(async () => {
      const debit = await Account.updateOne(
        {
          _id: fromId,
          balance: { $gte: amount }
        },
        {
          $inc: { balance: -amount }
        },
        { session }
      );

      if (debit.modifiedCount !== 1) {
        throw new Error("Insufficient balance or account unavailable");
      }

      const credit = await Account.updateOne(
        { _id: toId },
        {
          $inc: { balance: amount }
        },
        { session }
      );

      if (credit.modifiedCount !== 1) {
        throw new Error("Destination account unavailable");
      }
    });

    return { success: true };
  } finally {
    await session.endSession();
  }
}
```

This is a simplified example. Production financial systems also need idempotency, authorization, ledger records, concurrency handling, reconciliation, and audit trails.

## 14.7 Transaction Isolation Levels

Isolation defines how concurrent transactions interact with each other.

Common SQL isolation levels:

### 1. Read Uncommitted

A transaction may read changes that another transaction has not committed.

This can allow dirty reads.

### 2. Read Committed

A transaction reads only committed data.

A value may change between two reads inside the same transaction.

### 3. Repeatable Read

Repeated reads of the same row are protected from certain changes by concurrent transactions, depending on database implementation.

### 4. Serializable

Provides the strongest standard isolation level by making concurrent transactions behave as though they executed serially.

It can reduce concurrency or introduce transaction retries.

**Important:** Isolation behavior differs across database engines. Always check the database's actual implementation.

## 14.8 Common Transaction Problems

| Problem | Explanation |
|---|---|
| Dirty Read | Reading uncommitted data |
| Non-repeatable Read | Reading the same row twice and receiving different committed values |
| Phantom Read | Repeating a range query and seeing new or missing matching rows |
| Lost Update | One transaction overwrites another transaction's update |
| Deadlock | Transactions wait on each other in a cycle |

Applications should keep transactions reasonably short and be prepared to retry transient transaction failures where supported.

---

# 15. ACID Properties

## 15.1 What is ACID?

ACID describes four important properties of reliable database transactions.

- Atomicity
- Consistency
- Isolation
- Durability

## 15.2 Atomicity

Atomicity means a transaction is treated as one unit.

Either all required operations succeed or none of their changes are committed.

Example:

In a money transfer, both the debit and credit must succeed together.

## 15.3 Consistency

Consistency means a committed transaction must preserve the database's defined integrity constraints and business invariants.

Example:

An account balance must not become negative if the business rule prohibits negative balances.

The database can enforce some rules using constraints, while application logic enforces others.

## 15.4 Isolation

Isolation means concurrent transactions should not interfere in ways prohibited by the selected isolation level.

Example:

Two users trying to purchase the last available item should not both successfully reduce stock below zero.

## 15.5 Durability

Durability means that once a transaction is committed, its changes are preserved according to the database's durability guarantees, even after a crash or restart.

## 15.6 ACID Summary

| Property | Meaning | Example |
|---|---|---|
| Atomicity | All or nothing | Debit and credit together |
| Consistency | Preserve valid rules | Balance cannot violate constraints |
| Isolation | Safe concurrent execution | Two buyers cannot both claim the last item |
| Durability | Committed changes persist | Saved transaction survives restart |

**Interview point:** ACID describes transaction guarantees. It is not a database architecture or a database type.

---

# 16. CAP Theorem

## 16.1 What is CAP Theorem?

CAP theorem describes a fundamental trade-off in distributed data systems.

It focuses on three properties:

- Consistency
- Availability
- Partition Tolerance

A distributed system cannot guarantee all three properties simultaneously during a network partition.

## 16.2 Consistency

In the CAP context, consistency means that every successful read receives the most recent successful write, or an error.

This is a strong consistency definition, not simply the general idea of keeping data correct.

## 16.3 Availability

Every request to a non-failing node receives a response, even if that response may not contain the latest data.

## 16.4 Partition Tolerance

The system continues operating despite communication failures between parts of the distributed system.

Example:

Two database nodes cannot communicate because of a network failure.

## 16.5 Understanding CAP

```text
             CAP THEOREM

          CONSISTENCY (C)
                 /\
                /  \
               /    \
              /      \
             /        \
            /__________\
     AVAILABILITY (A)  PARTITION
                       TOLERANCE (P)
```

The key trade-off appears when a network partition occurs.

A distributed system must decide whether to:

- Reject or delay some requests to preserve strong consistency.
- Continue serving requests while allowing potentially stale or divergent data.

## 16.6 CP Systems

CP prioritizes consistency and partition tolerance.

During a partition, some requests may be rejected or delayed to prevent inconsistent results.

Useful when correctness is more important than serving every request immediately.

Examples of use cases:

- Financial records.
- Inventory reservation.
- Critical account state.

## 16.7 AP Systems

AP prioritizes availability and partition tolerance.

During a partition, the system continues serving requests, potentially returning data that is temporarily inconsistent.

After communication is restored, replicas may converge.

Useful when continued availability is important and temporary inconsistency is acceptable.

Examples of use cases:

- Some social media feeds.
- Distributed counters.
- Certain product catalog views.

## 16.8 What About CA?

CA means consistency and availability without partition tolerance.

In a truly distributed system, network partitions are possible, so partition tolerance cannot realistically be ignored.

A single-node database may provide consistent and available behavior in normal operation, but it does not solve distributed partition scenarios.

## 16.9 Important CAP Clarification

CAP does not mean a database permanently chooses only two properties under every circumstance.

The trade-off is specifically about behavior during a network partition.

A system may provide strong consistency during normal operation and make different choices when communication fails.

## 16.10 CAP vs ACID

| ACID | CAP |
|---|---|
| Transaction properties | Distributed system trade-offs |
| Atomicity, Consistency, Isolation, Durability | Consistency, Availability, Partition Tolerance |
| Focuses on transaction correctness | Focuses on behavior during network partitions |
| Applies to transaction processing | Applies to distributed data systems |

---

# 17. Designing Scalable REST APIs

## 17.1 What is a REST API?

REST stands for Representational State Transfer.

REST is an architectural style for designing networked applications.

A REST API exposes resources through URLs and uses HTTP methods to perform operations on those resources.

Example:

```text
GET    /api/v1/users
GET    /api/v1/users/123
POST   /api/v1/users
PATCH  /api/v1/users/123
DELETE /api/v1/users/123
```

## 17.2 REST Principles

### 1. Client-Server Separation

Frontend and backend have separate responsibilities.

### 2. Statelessness

Each request should contain the information needed to process it, rather than depending on hidden client session state stored inside a particular server instance.

### 3. Cacheability

Responses should indicate whether they can be cached.

### 4. Uniform Interface

Resources and operations follow consistent API conventions.

### 5. Layered System

Clients do not need to know whether they are communicating directly with the application server or through proxies and gateways.

### 6. Code on Demand

An optional REST constraint that allows a server to provide executable code to clients.

Most REST APIs do not need to use this constraint.

## 17.3 Correct HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve a resource | Get users |
| POST | Create a resource or trigger an operation | Create order |
| PUT | Replace a resource | Replace user profile |
| PATCH | Partially update a resource | Update username |
| DELETE | Remove a resource | Delete product |

GET should be safe: it should not intentionally change application state.

PUT and DELETE are defined as idempotent HTTP methods. POST is generally not idempotent by default.

## 17.4 HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted for processing |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized / authentication required |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

## 17.5 API Versioning

Versioning allows an API to evolve without immediately breaking existing clients.

Examples:

```text
/api/v1/users
/api/v2/users
```

When introducing a breaking change, a new version may be required.

Versioning strategies include:

- URL versioning.
- Header versioning.
- Media type versioning.

URL versioning is simple and commonly used.

## 17.6 Pagination

Pagination divides large datasets into smaller responses.

Without pagination, an API may return 100,000 records in one request.

This increases memory usage, response time, and network traffic.

### Offset Pagination

```text
GET /api/v1/products?page=2&limit=20
```

Example SQL:

```sql
SELECT *
FROM products
ORDER BY id
LIMIT 20 OFFSET 20;
```

Advantages:

- Easy to understand.
- Supports page-number navigation.

Disadvantages:

- Large offsets can become expensive.
- Concurrent inserts and deletes can cause records to shift between pages.

### Cursor Pagination

```text
GET /api/v1/products?limit=20&cursor=PRODUCT_120
```

Example SQL:

```sql
SELECT *
FROM products
WHERE id > 120
ORDER BY id
LIMIT 20;
```

Advantages:

- Better for large, frequently changing datasets.
- Avoids increasingly large offsets.
- Supports stable traversal when using an appropriate ordering key.

A production cursor should be opaque or validated, and pagination should use a stable ordering with a unique tie-breaker.

## 17.7 Filtering and Sorting

Filtering:

```text
GET /api/v1/products?category=electronics
```

Multiple filters:

```text
GET /api/v1/products?category=electronics&minPrice=500&maxPrice=5000
```

Sorting:

```text
GET /api/v1/products?sort=price&order=asc
```

Always validate query parameters and restrict which fields can be filtered or sorted.

Never directly trust user-supplied database field names or query operators.

## 17.8 Consistent API Response Structure

A consistent response format makes frontend integration easier.

Success:

```json
{
  "success": true,
  "message": "User retrieved successfully",
  "data": {
    "id": "123",
    "name": "Rahul"
  }
}
```

Error:

```json
{
  "success": false,
  "message": "User not found",
  "error": {
    "code": "USER_NOT_FOUND"
  }
}
```

Do not expose stack traces, internal database details, secrets, or sensitive user data in production responses.

## 17.9 API Validation

Never trust client input.

Example using Zod:

```javascript
import { z } from "zod";

const createUserSchema = z.object({
  name: z.string().min(2).max(100),
  email: z.string().email(),
  age: z.number().int().min(18).optional()
});

function validateCreateUser(data) {
  return createUserSchema.parse(data);
}
```

Validation should happen before executing business operations.

Also validate:

- Path parameters.
- Query parameters.
- Request headers when relevant.
- Uploaded files.
- Pagination values.
- Data types and allowed fields.

## 17.10 API Authentication and Authorization

Authentication answers:

**Who are you?**

Authorization answers:

**What are you allowed to do?**

Example:

```text
GET /api/v1/admin/users
```

A user may be authenticated but still not have permission to access an administrative endpoint.

Use role-based or permission-based authorization and enforce it on the server.

## 17.11 Idempotency

Idempotency means repeating an operation produces the same intended business outcome as performing it once.

It is especially important for:

- Payment processing.
- Order creation.
- Refund requests.
- Ticket booking.
- Financial operations.

Example request:

```http
POST /api/v1/payments
Idempotency-Key: payment-order-123
```

The server stores the result associated with the key and returns the previous result for a duplicate request, rather than processing the same payment again.

The implementation must define key ownership, expiration, request matching, and concurrent duplicate handling.

## 17.12 API Security

Important practices:

- Use HTTPS.
- Validate all input.
- Authenticate protected routes.
- Enforce authorization on every protected operation.
- Apply rate limiting.
- Use secure password hashing.
- Avoid leaking sensitive information.
- Configure CORS carefully.
- Protect against injection attacks.
- Apply request size limits.
- Secure cookies where used.
- Keep dependencies updated.

## 17.13 API Performance

To build scalable REST APIs:

1. Use appropriate database indexes.
2. Avoid unnecessary database queries.
3. Use pagination.
4. Cache frequently accessed data.
5. Avoid returning unnecessary fields.
6. Use compression where appropriate.
7. Use connection pooling.
8. Move slow background work into queues.
9. Apply rate limiting.
10. Monitor response time and error rates.

---

# 18. Production Backend Architecture

A production backend commonly combines multiple concepts from this module.

## 18.1 Example: Scalable E-Commerce Backend

```text
                      CLIENT
                         |
                         v
                  CDN / WAF
                         |
                         v
                   LOAD BALANCER
                         |
                         v
                    API GATEWAY
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          API 1        API 2        API 3
             |           |           |
             +-----------+-----------+
                         |
                 APPLICATION LAYERS
                         |
       +-----------------+-----------------+
       |                 |                 |
       v                 v                 v
   USER SERVICE     PRODUCT SERVICE    ORDER SERVICE
       |                 |                 |
       v                 v                 v
    USER DB          PRODUCT DB          ORDER DB
                         |
                         v
                    REDIS CACHE
                         |
                         v
                    MESSAGE QUEUE
                         |
             +-----------+-----------+
             |                       |
             v                       v
        EMAIL WORKER             PAYMENT WORKER
             |                       |
             v                       v
        EMAIL PROVIDER          PAYMENT PROVIDER
```

This is a conceptual architecture. A real deployment may use a modular monolith instead of separate services and may organize its databases, caches, and workers differently.

## 18.2 Request Flow

Imagine a user requests product information.

1. The client sends a request.
2. CDN or WAF applies relevant edge security and caching policies.
3. Load balancer selects a healthy API instance.
4. API middleware performs authentication and rate limiting where needed.
5. Controller validates the request.
6. Service layer applies business rules.
7. Service checks Redis for cached product information.
8. On a cache miss, the repository queries the database.
9. The result is returned and may be cached.
10. The API sends a response to the client.

## 18.3 Background Task Flow

Imagine a user completes an order.

1. The API validates the order.
2. The application performs required database operations.
3. The order is saved.
4. A reliable event or background job is published.
5. A worker consumes the event.
6. The worker sends an email or creates a ticket.
7. The system records job status and handles failures.

For business-critical events, simply writing to the database and separately publishing a message can create a dual-write problem. A transactional outbox pattern can help ensure that database changes and event publication are coordinated reliably.

---

# 19. Industry Best Practices

## 19.1 Keep Business Logic Out of Controllers

Controllers should focus on HTTP concerns.

Services should contain business rules.

Repositories should manage database access where a repository abstraction is useful.

## 19.2 Use Proper Database Indexes

Analyze actual query patterns before creating indexes.

Monitor slow queries and query execution plans.

## 19.3 Avoid Unnecessary Microservices

Start with a modular monolith when it meets the requirements.

Split services when independent ownership, deployment, scaling, or fault isolation justifies the cost.

## 19.4 Use Distributed Caching Carefully

Define:

- What should be cached?
- How long should it remain cached?
- How will it be invalidated?
- What happens if Redis is unavailable?
- Can stale data cause business problems?

## 19.5 Design for Failure

Every external dependency can fail.

Use:

- Timeouts.
- Bounded retries.
- Exponential backoff with jitter.
- Circuit breakers where appropriate.
- Graceful degradation.
- Fallback behavior when safe.

Avoid unlimited retries, which can make an outage worse.

## 19.6 Use Observability

A production system should provide:

- Logs: What happened?
- Metrics: How often and how much?
- Traces: Where did the request spend time?

Useful metrics include:

- Request rate.
- Error rate.
- Response latency.
- CPU and memory usage.
- Database connection count.
- Cache hit ratio.
- Queue depth.
- Worker failure rate.

## 19.7 Design for Idempotency

Any operation that may be retried should be considered for idempotency.

Especially:

- Payment processing.
- Order creation.
- Webhook handling.
- Queue consumers.
- Inventory updates.

## 19.8 Use Database Transactions for Critical Operations

Use transactions when multiple related database operations must succeed or fail together.

Do not keep transactions open while waiting for slow external API calls.

For workflows spanning multiple independent services, consider the Saga pattern rather than assuming one database transaction can cover everything.

## 19.9 Avoid Premature Optimization

Do not introduce:

- Kafka before needing event streaming.
- Kubernetes before needing container orchestration.
- Microservices before needing independent service boundaries.
- Redis before identifying a caching or shared-state requirement.
- Sharding before simpler database optimizations are insufficient.

Measure the bottleneck first.

---

# 20. Common System Design Problems

These examples help connect the concepts to practical engineering decisions.

## 20.1 Design a URL Shortener

Example: A long URL becomes a short link.

Requirements:

- Generate unique short codes.
- Redirect users to the original URL.
- Support high read traffic.
- Track analytics if required.

Possible design:

```text
CLIENT
  |
  v
API SERVER
  |
  +------> REDIS CACHE
  |
  v
DATABASE
  |
  v
ORIGINAL URL
```

Key concepts:

- REST API design.
- Unique ID generation.
- Database indexing.
- Cache-aside.
- Horizontal scaling.
- Read-heavy workload optimization.

## 20.2 Design an Online Ticket Booking System

Requirements:

- Users view available tickets.
- Users reserve tickets.
- Users pay.
- Users receive ticket confirmation.
- Duplicate bookings must be prevented.

Important concepts:

- Database transactions.
- Atomic inventory updates.
- Idempotency keys.
- Payment webhooks.
- Message queues.
- Rate limiting.
- Distributed locking only where necessary.
- Reconciliation of payment and booking states.

A critical rule: Never trust only the frontend to prevent two users from purchasing the same last ticket. The backend and database must enforce the reservation rules.

## 20.3 Design a Chat Application

Requirements:

- Real-time messaging.
- Private conversations.
- Online status.
- Message history.
- Notifications.

Possible design:

```text
CLIENT
  |
  v
LOAD BALANCER
  |
  v
WEBSOCKET SERVERS
  |
  +------> REDIS PUB/SUB
  |
  v
MESSAGE DATABASE
  |
  v
MESSAGE QUEUE
  |
  v
NOTIFICATION WORKERS
```

Important concepts:

- WebSockets.
- Horizontal scaling.
- Pub/Sub.
- Message persistence.
- Message ordering.
- Queues.
- Database indexing.

## 20.4 Design an E-Commerce Application

Requirements:

- User accounts.
- Product catalog.
- Shopping cart.
- Orders.
- Payments.
- Inventory.
- Notifications.

Start with a modular monolith and define clear modules. Introduce independent services only when justified by scaling or organizational needs.

Important concepts:

- MVC and layered architecture.
- Caching.
- Database transactions.
- Read replication.
- Queues.
- Rate limiting.
- Idempotency.
- Observability.

---

# 21. Interview Questions and Answers

## Basic Questions

### 1. What is backend architecture?

Backend architecture defines how server-side components, business logic, databases, and services are organized and communicate.

### 2. What is client-server architecture?

It is a model where clients send requests to servers, and servers process those requests and return responses.

### 3. What is monolithic architecture?

An architecture in which the major application components are packaged and deployed as one application unit.

### 4. What is microservices architecture?

An architecture in which an application is divided into independently deployable services organized around business capabilities.

### 5. What is the main difference between monolith and microservices?

A monolith has one main deployment unit, while microservices have multiple independently deployable service units.

### 6. What is MVC?

MVC stands for Model-View-Controller. It separates data-related responsibilities, presentation, and request coordination.

### 7. What is layered architecture?

It organizes application responsibilities into layers such as controllers, services, repositories, and databases.

### 8. Can MVC and layered architecture be used together?

Yes. They solve related but different organizational problems and are frequently combined.

## Scaling Questions

### 9. What is load balancing?

It distributes incoming traffic across multiple servers or application instances.

### 10. What is horizontal scaling?

Adding more servers or instances to handle increasing workloads.

### 11. What is vertical scaling?

Increasing the CPU, RAM, or other resources of an existing machine.

### 12. Which is better: horizontal or vertical scaling?

Neither is universally better. Vertical scaling is simpler, while horizontal scaling can support larger distributed workloads but introduces complexity.

### 13. What is database sharding?

Sharding distributes a database's data across multiple database partitions or servers.

### 14. What is database replication?

Replication maintains copies of data across multiple database nodes.

### 15. What is connection pooling?

It reuses a managed set of database connections rather than creating a new connection for every operation.

## Caching and Queue Questions

### 16. What is caching?

Caching temporarily stores frequently accessed data to reduce latency and repeated work.

### 17. What is cache-aside?

The application checks the cache first, loads data from the database on a cache miss, and then populates the cache.

### 18. What is cache invalidation?

The process of removing or updating cached data when the underlying source data changes.

### 19. What is cache stampede?

A situation where many requests simultaneously attempt to reload the same expired cache entry.

### 20. What is a message queue?

A system that stores messages until consumers process them, allowing asynchronous communication.

### 21. What is a dead-letter queue?

A queue that stores messages that cannot be processed successfully after configured delivery or retry attempts.

### 22. What is the difference between RabbitMQ and Kafka?

RabbitMQ is commonly used as a message broker for task and message delivery. Kafka is a distributed event-streaming platform designed to store and distribute event streams to multiple consumers.

### 23. What is idempotency?

An operation is idempotent when repeating it does not create additional unintended effects.

## Database Questions

### 24. What is a database transaction?

A transaction groups multiple database operations into one logical unit that can be committed or rolled back.

### 25. What are ACID properties?

Atomicity, Consistency, Isolation, and Durability.

### 26. What is atomicity?

All operations in a transaction succeed together or their uncommitted changes are rolled back.

### 27. What is isolation?

It controls how concurrent transactions interact and what changes they can observe.

### 28. What is durability?

Committed changes are preserved according to the database's durability guarantees.

### 29. What is a deadlock?

A situation where transactions wait for resources held by each other, preventing progress.

### 30. What is the CAP theorem?

It describes the trade-off between consistency and availability when a distributed system experiences a network partition.

## API Design Questions

### 31. What is REST?

REST is an architectural style for designing networked systems around resources and a uniform interface.

### 32. What is API pagination?

Pagination divides large API responses into smaller pages or batches.

### 33. What is cursor pagination?

It uses a position marker or cursor to retrieve the next set of records.

### 34. What is API versioning?

It allows APIs to evolve while maintaining compatibility with existing clients.

### 35. What is rate limiting?

It restricts how frequently a client can make requests within a defined period.

### 36. What is HTTP 429?

It means Too Many Requests. The client has exceeded the applicable rate limit.

### 37. Why is idempotency important in payment APIs?

It prevents retries or duplicate requests from unintentionally creating multiple payment operations.

### 38. What is an API Gateway?

It is an entry point that routes requests to backend services and may also provide authentication, rate limiting, and other cross-cutting functions.

### 39. What is a circuit breaker?

It temporarily stops calls to a failing dependency to prevent repeated failures from overwhelming the system.

### 40. What is eventual consistency?

A distributed system is eventually consistent when replicas may temporarily disagree but are expected to converge if updates stop and communication recovers.

## Advanced Questions

### 41. Why should microservices own their databases?

It reduces direct data coupling and allows services to control their own data model and changes.

### 42. What is the Saga pattern?

It coordinates a business transaction across multiple services using a sequence of local transactions and compensating actions when necessary.

### 43. What is a distributed transaction?

A transaction that spans multiple independent resources or services.

### 44. Why are distributed transactions difficult?

Because network failures, partial success, independent databases, and service unavailability make atomic coordination difficult.

### 45. What is the transactional outbox pattern?

It stores a business update and an event record in the same local database transaction. A separate publisher later sends the event to the message broker.

### 46. Why should an API server be stateless?

Stateless servers can be scaled more easily because requests do not depend on data stored only in a particular server instance.

### 47. What is a cache hit ratio?

The percentage of cache lookups that find the requested data.

### 48. Why is database indexing important?

Indexes reduce the amount of data a database must examine for supported queries, improving retrieval performance at the cost of storage and write overhead.

### 49. What is backpressure?

Backpressure is a mechanism for preventing a faster producer from overwhelming a slower consumer.

### 50. How would you improve a slow REST API?

Measure the bottleneck first. Then examine query plans, indexes, unnecessary queries, response size, caching, connection pooling, external dependencies, and background processing.

---

# 22. Practical Assignments

Complete these assignments to understand how production backend architecture works.

## Beginner Level

- [ ] Build a Node.js application using MVC architecture.
- [ ] Separate controllers, services, and repositories.
- [ ] Create CRUD APIs for users and products.
- [ ] Implement pagination and filtering.
- [ ] Add input validation using Zod.
- [ ] Implement API versioning.

## Intermediate Level

- [ ] Add Redis caching to product APIs.
- [ ] Implement cache invalidation after product updates.
- [ ] Implement rate limiting for login and public endpoints.
- [ ] Configure database connection pooling.
- [ ] Implement background email jobs using BullMQ.
- [ ] Implement a database transaction for an order operation.
- [ ] Add API health and readiness endpoints.
- [ ] Add structured request logging.

## Advanced Level

- [ ] Deploy multiple backend instances behind a load balancer.
- [ ] Build a small microservices application with User and Order services.
- [ ] Implement asynchronous communication using a message broker.
- [ ] Implement idempotent queue consumers.
- [ ] Design a transactional outbox workflow.
- [ ] Implement distributed tracing across services.
- [ ] Design a ticket booking system that prevents duplicate reservations.
- [ ] Document the architecture with diagrams and trade-off explanations.

---

# 23. Quick Revision Cheat Sheet

| Concept | One-Line Explanation |
|---|---|
| Client-Server | Clients request services from servers |
| Monolithic | One main deployable application |
| Microservices | Multiple independently deployable services |
| MVC | Model, View, Controller |
| Layered Architecture | Organizes code into responsibility-based layers |
| Load Balancer | Distributes traffic across servers |
| Vertical Scaling | Increase resources of one machine |
| Horizontal Scaling | Add more machines |
| Replication | Maintain copies of data |
| Sharding | Distribute data across partitions |
| Indexing | Speed up supported database queries |
| Caching | Store frequently accessed data temporarily |
| Cache Hit | Data found in cache |
| Cache Miss | Data not found in cache |
| Cache Invalidation | Remove or refresh stale cached data |
| Message Queue | Stores messages for asynchronous processing |
| Producer | Publishes messages |
| Consumer | Processes messages |
| Dead-Letter Queue | Holds repeatedly failed messages |
| Rate Limiting | Restricts request frequency |
| Token Bucket | Allows controlled bursts using replenished tokens |
| Transaction | Group of database operations |
| ACID | Atomicity, Consistency, Isolation, Durability |
| CAP | Consistency, Availability, Partition Tolerance |
| REST | Architectural style for network APIs |
| Pagination | Divides large responses into smaller pages |
| Idempotency | Repeated operation has the same intended outcome |
| API Gateway | Routes and manages API requests |
| Circuit Breaker | Temporarily stops calls to failing dependencies |
| Eventual Consistency | Replicas converge over time |
| Saga | Coordinates distributed business transactions |

---

# 24. Module Completion Checklist

You should be able to explain and implement the following before marking this module complete.

## Architecture Fundamentals

- [ ] Explain client-server architecture.
- [ ] Explain monolithic architecture.
- [ ] Explain microservices architecture.
- [ ] Understand MVC architecture.
- [ ] Understand layered architecture.
- [ ] Compare different architecture patterns.

## Scalability

- [ ] Explain load balancing.
- [ ] Understand load balancing algorithms.
- [ ] Compare horizontal and vertical scaling.
- [ ] Understand database indexing.
- [ ] Understand database replication.
- [ ] Understand database sharding.
- [ ] Understand connection pooling.

## Performance

- [ ] Explain caching.
- [ ] Implement cache-aside using Redis.
- [ ] Understand write-through and write-behind caching.
- [ ] Understand cache invalidation.
- [ ] Understand cache stampede.
- [ ] Understand message queues.
- [ ] Implement background jobs using BullMQ.

## Database Reliability

- [ ] Understand database transactions.
- [ ] Implement a MongoDB transaction.
- [ ] Explain ACID properties.
- [ ] Understand transaction isolation.
- [ ] Understand deadlocks.
- [ ] Explain CAP theorem.
- [ ] Understand eventual consistency.

## API Design

- [ ] Design RESTful endpoints.
- [ ] Understand HTTP methods and status codes.
- [ ] Implement API pagination.
- [ ] Implement filtering and sorting.
- [ ] Understand API versioning.
- [ ] Implement rate limiting.
- [ ] Understand idempotency.
- [ ] Design APIs with security and scalability in mind.

## Final Industry-Level Goal

After completing this module, you should be able to:

1. Design the backend architecture for an e-commerce, chat, or ticket-booking application.
2. Explain why you selected a monolith or microservices architecture.
3. Identify performance bottlenecks and choose appropriate scaling strategies.
4. Design caching and message queue workflows.
5. Protect critical operations using transactions and idempotency.
6. Explain consistency and availability trade-offs.
7. Design REST APIs that are secure, maintainable, and scalable.
8. Explain architectural decisions and their trade-offs in a software engineering interview.

---

**End of Module 15 — Backend Architecture & System Design**

**Next recommended module:** Module 16 — Advanced Backend Engineering & Production Patterns (Distributed Systems, Event-Driven Architecture, Saga Pattern, Transactional Outbox, Observability, Fault Tolerance, and Reliability Engineering).