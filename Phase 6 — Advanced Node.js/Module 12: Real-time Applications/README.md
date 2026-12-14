# Module 12: Real-time Applications in Node.js

A practical guide to building real-time applications using **Node.js, WebSockets, and Socket.IO**.

This module covers real-time communication, broadcasting, rooms, namespaces, private messaging, online/offline status, notifications, and chat application architecture.

---

## 1. What Are Real-time Applications?

A real-time application allows the server and clients to exchange information instantly, without requiring the client to repeatedly refresh the page or request new data.

### Traditional HTTP communication

In traditional HTTP communication:

1. Client sends a request.
2. Server processes the request.
3. Server sends a response.
4. Connection is generally closed or reused according to HTTP behavior.

Example:

```js
fetch("/api/messages")
  .then((res) => res.json())
  .then((data) => console.log(data));
```

If a new message arrives after this request, the client will not automatically receive it. It must request the server again.

### Real-time communication

With real-time communication:

1. Client connects to the server.
2. A persistent communication connection is established.
3. Server can send information whenever an event occurs.
4. Client receives updates immediately.

Examples:

- WhatsApp-style chat applications.
- Live notifications.
- Online user indicators.
- Live sports scores.
- Collaborative editing.
- Live tracking systems.

### HTTP vs Real-time Communication

| Feature | Traditional HTTP | WebSocket |
|---|---|---|
| Communication | Request-response | Two-way |
| Connection | Usually independent requests | Persistent |
| Server can initiate updates | Not directly | Yes |
| Real-time updates | Requires polling or another mechanism | Supported |
| Typical use | REST APIs | Chat, live updates |

---

## 2. What Are WebSockets?

WebSocket is a communication protocol that provides full-duplex communication between a client and a server over a single connection.

Full-duplex means both sides can send and receive data independently.

### How WebSockets work

1. Client sends an HTTP request asking to upgrade the connection.
2. Server accepts the WebSocket upgrade.
3. The connection becomes a WebSocket connection.
4. Both sides can exchange messages until the connection closes.

### WebSocket connection flow

```text
Client                    Node.js Server
  |                              |
  |------ HTTP Upgrade --------->|
  |                              |
  |<----- 101 Switching ---------|
  |                              |
  |====== WebSocket Connected ===|
  |                              |
  |------ Send Message --------->|
  |                              |
  |<----- Receive Message -------|
  |                              |
  |------ Send Message --------->|
  |                              |
  |====== Connection Closed =====|
```

### WebSocket URL formats

```text
ws://localhost:3000
wss://example.com
```

- `ws://` — WebSocket without TLS encryption.
- `wss://` — Secure WebSocket using TLS.

Use `wss://` in production.

### When should you use WebSockets?

Use WebSockets when your application needs continuous, two-way communication.

Examples:

- Chat applications.
- Live dashboards.
- Multiplayer games.
- Collaborative applications.
- Real-time monitoring.

---

## 3. Creating a WebSocket Server in Node.js

Node.js does not include a high-level WebSocket server API in its standard HTTP module. You can use the `ws` package.

### Step 1: Create a project

```bash
mkdir websocket-demo
cd websocket-demo
npm init -y
npm install ws
```

### Step 2: Create `server.js`

```js
const WebSocket = require("ws");

const server = new WebSocket.Server({
  port: 3000,
});

console.log("WebSocket server running on port 3000");

server.on("connection", (socket) => {
  console.log("Client connected");

  socket.send("Welcome to the WebSocket server!");

  socket.on("message", (message) => {
    console.log("Received:", message.toString());

    socket.send(`Server received: ${message}`);
  });

  socket.on("close", () => {
    console.log("Client disconnected");
  });

  socket.on("error", (error) => {
    console.error("WebSocket error:", error);
  });
});
```

### Step 3: Create `client.html`

```html
<!DOCTYPE html>
<html>
  <body>
    <h2>WebSocket Client</h2>

    <input id="message" placeholder="Enter message" />
    <button onclick="sendMessage()">Send</button>

    <div id="output"></div>

    <script>
      const socket = new WebSocket("ws://localhost:3000");

      const output = document.getElementById("output");

      socket.onopen = () => {
        output.innerHTML += "<p>Connected to server</p>";
      };

      socket.onmessage = (event) => {
        output.innerHTML += `<p>${event.data}</p>`;
      };

      socket.onclose = () => {
        output.innerHTML += "<p>Disconnected</p>";
      };

      function sendMessage() {
        const message = document.getElementById("message").value;

        if (socket.readyState === WebSocket.OPEN) {
          socket.send(message);
        }
      }
    </script>
  </body>
</html>
```

Open the HTML file in a browser and run the server:

```bash
node server.js
```

You now have a basic WebSocket connection.

**Important:** In production, render untrusted message content using safe DOM methods such as `textContent`, not `innerHTML`.

---

## 4. What Is Socket.IO?

Socket.IO is a real-time communication library that makes it easier to build event-driven applications.

It provides features such as:

- Automatic reconnection.
- Event-based communication.
- Broadcasting.
- Rooms.
- Namespaces.
- Acknowledgements.
- Connection state management.
- Fallback transports when WebSocket is unavailable.

**Socket.IO is not the same protocol as raw WebSocket.** A Socket.IO client cannot directly communicate with a plain WebSocket server.

### WebSocket vs Socket.IO

| Feature | WebSocket | Socket.IO |
|---|---|---|
| Type | Communication protocol | Communication library |
| Two-way communication | Yes | Yes |
| Automatic reconnection | Must implement | Built in |
| Broadcasting | Must implement | Built in |
| Rooms | Must implement | Built in |
| Event-based API | Basic messages | Yes |
| Fallback transport | No | Yes |
| Built-in acknowledgements | No | Yes |

### When to choose?

- Choose raw WebSockets when you need a lightweight protocol and want to control the implementation.
- Choose Socket.IO when you want rooms, events, reconnection, and easier application development.

---

## 5. Installing Socket.IO

Create a project:

```bash
mkdir socketio-demo
cd socketio-demo
npm init -y
npm install express socket.io
```

For a browser client, you can load the Socket.IO client script from the server's `/socket.io/socket.io.js` endpoint.

### Project structure

```text
socketio-demo/
│
├── server.js
├── package.json
│
└── public/
    └── index.html
```

### Create `server.js`

```js
const express = require("express");
const http = require("http");
const { Server } = require("socket.io");

const app = express();
const server = http.createServer(app);

const io = new Server(server);

app.use(express.static("public"));

io.on("connection", (socket) => {
  console.log("User connected:", socket.id);

  socket.emit("welcome", "Welcome to Socket.IO!");

  socket.on("message", (data) => {
    console.log("Received:", data);

    socket.emit("response", "Message received");
  });

  socket.on("disconnect", () => {
    console.log("User disconnected:", socket.id);
  });
});

server.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

### Create `public/index.html`

```html
<!DOCTYPE html>
<html>
  <body>
    <h2>Socket.IO Demo</h2>

    <input id="message" placeholder="Enter message" />
    <button onclick="sendMessage()">Send</button>

    <div id="output"></div>

    <script src="/socket.io/socket.io.js"></script>

    <script>
      const socket = io();

      const output = document.getElementById("output");

      socket.on("welcome", (message) => {
        output.textContent += message + "\n";
      });

      socket.on("response", (message) => {
        output.textContent += message + "\n";
      });

      function sendMessage() {
        const message = document.getElementById("message").value;

        socket.emit("message", message);
      }
    </script>
  </body>
</html>
```

Run:

```bash
node server.js
```

Open `http://localhost:3000` in multiple browser tabs and test the communication.

---

## 6. Understanding Real-time Communication

Socket.IO uses events to exchange information between clients and the server.

Two important methods are:

### `emit()`

Sends an event with optional data.

```js
socket.emit("message", "Hello server");
```

### `on()`

Listens for an event.

```js
socket.on("message", (data) => {
  console.log(data);
});
```

### Communication directions

**Client to server:**

```js
socket.emit("send-message", {
  text: "Hello",
});
```

**Server receives client event:**

```js
socket.on("send-message", (data) => {
  console.log(data);
});
```

**Server to client:**

```js
socket.emit("notification", {
  text: "New notification",
});
```

**Client receives server event:**

```js
socket.on("notification", (data) => {
  console.log(data.text);
});
```

### Common Socket.IO methods

| Method | Purpose |
|---|---|
| `io.on()` | Listen for server-level events |
| `socket.on()` | Listen for socket events |
| `socket.emit()` | Send event to a socket |
| `io.emit()` | Send event to all connected sockets |
| `socket.broadcast.emit()` | Send to everyone except sender |
| `socket.join()` | Join a room |
| `socket.leave()` | Leave a room |
| `io.to()` | Target a room |
| `socket.disconnect()` | Disconnect a socket |

---

## 7. Broadcasting

Broadcasting means sending a message to multiple connected clients.

### A. Send to every connected client

```js
io.emit("announcement", "Server maintenance at 10 PM");
```

Every connected client receives the event.

### B. Send to everyone except the sender

```js
socket.broadcast.emit("new-message", {
  message: "Hello everyone",
});
```

The sender does not receive this broadcast.

### C. Send only to the sender

```js
socket.emit("private-response", {
  message: "Only you can see this",
});
```

### Example: Live announcement system

Server:

```js
io.on("connection", (socket) => {
  socket.on("send-announcement", (message) => {
    io.emit("announcement", message);
  });
});
```

Client:

```js
socket.emit("send-announcement", "New event tomorrow");

socket.on("announcement", (message) => {
  console.log(message);
});
```

**Use case:** Admin sends an announcement and every connected user receives it immediately.

---

## 8. Rooms in Socket.IO

A room is a logical group of sockets.

Rooms allow you to send messages to selected users rather than everyone.

Examples:

- Group chat.
- Project discussion rooms.
- Support chat rooms.
- Team meetings.
- Multiplayer game rooms.

### Joining a room

```js
io.on("connection", (socket) => {
  socket.on("join-room", (roomId) => {
    socket.join(roomId);

    console.log(`${socket.id} joined ${roomId}`);
  });
});
```

### Sending a message to a room

```js
io.on("connection", (socket) => {
  socket.on("send-message", ({ roomId, message }) => {
    io.to(roomId).emit("receive-message", {
      message,
    });
  });
});
```

Every socket in that room receives the message, including the sender.

### Excluding the sender

```js
socket.to(roomId).emit("receive-message", {
  message: "New group message",
});
```

### Leaving a room

```js
socket.leave(roomId);
```

### Complete room example

```js
io.on("connection", (socket) => {
  socket.on("join-room", (roomId) => {
    socket.join(roomId);
  });

  socket.on("send-message", ({ roomId, message }) => {
    io.to(roomId).emit("receive-message", {
      sender: socket.id,
      message,
    });
  });

  socket.on("leave-room", (roomId) => {
    socket.leave(roomId);
  });
});
```

**Important:** Do not trust arbitrary room IDs from the client. Verify that the authenticated user is allowed to join the requested room.

---

## 9. Namespaces in Socket.IO

A namespace is a separate communication channel within a Socket.IO server.

It helps organize different real-time features.

Examples:

```text
/
├── /chat
├── /notifications
└── /admin
```

### Creating a namespace

```js
const chatNamespace = io.of("/chat");

chatNamespace.on("connection", (socket) => {
  console.log("User connected to chat");

  socket.on("message", (message) => {
    chatNamespace.emit("message", message);
  });
});
```

### Connecting from the client

```js
const chatSocket = io("/chat");

chatSocket.on("message", (message) => {
  console.log(message);
});
```

### Another namespace

```js
const notificationNamespace = io.of("/notifications");

notificationNamespace.on("connection", (socket) => {
  console.log("Notification user connected");
});
```

### Rooms vs Namespaces

| Rooms | Namespaces |
|---|---|
| Group sockets inside a namespace | Separate communication channels |
| Useful for group conversations | Useful for separating features |
| Example: `room-101` | Example: `/chat` |
| `socket.join()` | `io.of()` |

**Remember:** Rooms organize users within a namespace. Namespaces separate communication channels.

---

## 10. Private Messaging

Private messaging allows one user to send a message to another user.

A basic implementation can use a room for each authenticated user's ID.

### Concept

```text
User A
  |
  | Sends message to User B
  |
Node.js Server
  |
  | Finds User B's personal room
  |
User B receives message
```

### Server implementation

```js
io.on("connection", (socket) => {
  const userId = socket.user.id;

  socket.join(`user:${userId}`);

  socket.on("private-message", async ({ receiverId, message }) => {
    // Validate receiver and message.
    // Persist the message in the database first.

    io.to(`user:${receiverId}`).emit("new-private-message", {
      senderId: userId,
      message,
    });
  });
});
```

The example assumes `socket.user` was populated by authentication middleware before the connection was accepted.

### Client implementation

```js
socket.emit("private-message", {
  receiverId: "USER_ID",
  message: "Hello, how are you?",
});

socket.on("new-private-message", (data) => {
  console.log("New message:", data);
});
```

### Important security rules

- Authenticate every socket connection.
- Get the sender ID from the authenticated socket, not from client-provided data.
- Validate the receiver's ID.
- Check whether the sender is allowed to message the receiver.
- Save messages in MongoDB before acknowledging successful delivery.
- Never expose private messages to unauthorized users.

**Important:** Socket.IO delivery alone does not provide permanent message storage. Use a database for message history.

---

## 11. Online and Offline Status

Online/offline status tells users whether another user is currently connected.

Examples:

- Green dot = Online.
- Grey dot = Offline.
- Last seen = Last time the user was active.

### Basic concept

```text
User connects
     |
     v
Mark user as online
     |
     v
Notify relevant clients
     |
     v
User disconnects
     |
     v
Mark user as offline
```

### Basic implementation

```js
const onlineUsers = new Map();

io.on("connection", (socket) => {
  const userId = socket.user.id;

  onlineUsers.set(userId, socket.id);

  io.emit("user-online", userId);

  socket.on("disconnect", () => {
    onlineUsers.delete(userId);

    io.emit("user-offline", userId);
  });
});
```

This is a simplified single-server implementation.

### Important: Multiple device support

A user may connect from:

- Mobile phone.
- Laptop.
- Desktop.
- Multiple browser tabs.

If the user disconnects from one device, they should not become offline while another device is still connected.

Use a structure that tracks multiple socket IDs per user:

```js
const onlineUsers = new Map();

function addUser(userId, socketId) {
  if (!onlineUsers.has(userId)) {
    onlineUsers.set(userId, new Set());
  }

  onlineUsers.get(userId).add(socketId);
}

function removeUser(userId, socketId) {
  const sockets = onlineUsers.get(userId);

  if (!sockets) return;

  sockets.delete(socketId);

  if (sockets.size === 0) {
    onlineUsers.delete(userId);
  }
}
```

Use these functions during connection and disconnection.

### Production considerations

For multiple Node.js server instances, in-memory maps are insufficient. Use a shared store such as Redis to track connections and presence.

Also consider heartbeat failures, temporary network loss, and reconnects before declaring a user offline.

---

## 12. Real-time Notifications

Real-time notifications allow users to receive updates without refreshing the application.

Examples:

- New message received.
- Someone liked a post.
- Payment successful.
- New order placed.
- Admin announcement.
- Assignment deadline reminder.

### Architecture

```text
Application Event
       |
       v
Node.js Backend
       |
       v
Save Notification in MongoDB
       |
       v
Find Target User
       |
       v
Socket.IO Personal Room
       |
       v
Client Receives Notification
```

### Server implementation

```js
async function sendNotification(userId, notification) {
  const savedNotification = await Notification.create({
    userId,
    title: notification.title,
    message: notification.message,
    read: false,
  });

  io.to(`user:${userId}`).emit("new-notification", {
    id: savedNotification._id,
    title: savedNotification.title,
    message: savedNotification.message,
    read: savedNotification.read,
  });
}
```

### Client implementation

```js
socket.on("new-notification", (notification) => {
  console.log("Notification:", notification);
});
```

### Why save notifications in MongoDB?

Suppose a user is offline when a notification is generated.

If the notification exists only in Socket.IO, the user may miss it.

If the notification is stored in MongoDB:

1. User can log in later.
2. Backend fetches unread notifications.
3. User can view previous notifications.
4. User can mark notifications as read.

**Best practice:** Use Socket.IO for instant delivery and MongoDB for permanent storage.

---

## 13. Chat Application Architecture

Now combine the concepts to understand how a real chat application works.

A chat application generally includes:

- Authentication.
- User management.
- Conversations.
- Message storage.
- Real-time communication.
- Online/offline status.
- Typing indicators.
- Message delivery status.
- Read receipts.
- Notifications.

### High-level architecture

```text
                  Frontend
               React / Next.js
                      |
             HTTP API + Socket.IO
                      |
                      v
              Node.js Backend
                      |
        +-------------+-------------+
        |             |             |
        v             v             v
   Auth System    REST APIs     Socket.IO
        |             |             |
        |             |             |
        v             v             v
       JWT        Controllers   Real-time Events
                      |
                      v
                  MongoDB
        +-------------+-------------+
        |             |             |
        v             v             v
      Users      Messages     Conversations
                      |
                      v
               Notifications
```

### Suggested project structure

```text
chat-application/
│
├── server/
│   │
│   ├── config/
│   │   └── db.js
│   │
│   ├── models/
│   │   ├── User.js
│   │   ├── Message.js
│   │   ├── Conversation.js
│   │   └── Notification.js
│   │
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── messageController.js
│   │   └── conversationController.js
│   │
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── messageRoutes.js
│   │   └── conversationRoutes.js
│   │
│   ├── middleware/
│   │   └── authMiddleware.js
│   │
│   ├── sockets/
│   │   ├── index.js
│   │   ├── chatHandler.js
│   │   └── presenceHandler.js
│   │
│   ├── utils/
│   │   └── notificationService.js
│   │
│   ├── app.js
│   ├── server.js
│   └── package.json
│
└── client/
    └── ...
```

### Database design

#### User collection

```js
{
  _id: ObjectId,
  name: "Monty",
  email: "monty@example.com",
  password: "hashed_password",
  profileImage: "image_url",
  createdAt: Date
}
```

#### Conversation collection

```js
{
  _id: ObjectId,
  participants: [
    ObjectId("USER_ID_1"),
    ObjectId("USER_ID_2")
  ],
  isGroup: false,
  createdAt: Date
}
```

#### Message collection

```js
{
  _id: ObjectId,
  conversationId: ObjectId,
  senderId: ObjectId,
  text: "Hello!",
  status: "sent",
  createdAt: Date
}
```

#### Notification collection

```js
{
  _id: ObjectId,
  userId: ObjectId,
  title: "New Message",
  message: "You received a message",
  read: false,
  createdAt: Date
}
```

These are illustrative document structures. Add validation, indexes, and appropriate Mongoose schemas in a real project.

### Message sending workflow

```text
User A opens chat
       |
       v
Connects to Socket.IO
       |
       v
Authenticates connection
       |
       v
Joins authorized conversation room
       |
       v
User A sends message
       |
       v
Server validates request
       |
       v
Server saves message in MongoDB
       |
       v
Server emits message to conversation room
       |
       v
User B receives message instantly
       |
       v
Client updates chat interface
```

### Important chat application features

| Feature | Purpose |
|---|---|
| Authentication | Identify users |
| Conversations | Organize chats |
| Messages | Store chat history |
| Rooms | Manage group communication |
| Private messaging | Send direct messages |
| Typing indicator | Show who is typing |
| Online status | Show active users |
| Delivery status | Track message delivery |
| Read receipts | Track message reading |
| Notifications | Alert users |
| Pagination | Load older messages efficiently |

### Delivery status vs read receipts

These are different concepts:

- **Sent:** Server has accepted and stored the message.
- **Delivered:** Message has reached at least one relevant recipient device.
- **Read:** Recipient has opened or acknowledged the message.

A production implementation should define these states precisely, especially when a user has multiple devices.

---

## 14. Typing Indicators

A typing indicator tells another user that someone is currently typing.

### Server

```js
io.on("connection", (socket) => {
  socket.on("typing", ({ conversationId }) => {
    socket.to(conversationId).emit("user-typing", {
      userId: socket.user.id,
    });
  });

  socket.on("stop-typing", ({ conversationId }) => {
    socket.to(conversationId).emit("user-stop-typing", {
      userId: socket.user.id,
    });
  });
});
```

### Client

```js
socket.emit("typing", {
  conversationId: "CONVERSATION_ID",
});

socket.emit("stop-typing", {
  conversationId: "CONVERSATION_ID",
});
```

**Important:** Verify conversation membership before allowing these events. Use a short timeout or debounce on the client so typing indicators do not remain stuck.

---

## 15. Socket.IO Authentication

Real-time connections must also be protected.

A user should not be able to connect as another user by simply sending a different user ID.

Socket.IO supports middleware that runs when a socket connects.

### Server authentication middleware

```js
const jwt = require("jsonwebtoken");

io.use((socket, next) => {
  try {
    const token = socket.handshake.auth.token;

    if (!token) {
      return next(new Error("Authentication required"));
    }

    const decoded = jwt.verify(token, process.env.JWT_SECRET);

    socket.user = {
      id: decoded.id,
    };

    next();
  } catch {
    next(new Error("Invalid authentication token"));
  }
});
```

### Client connection

```js
const socket = io("http://localhost:3000", {
  auth: {
    token: accessToken,
  },
});
```

### Important security practices

- Verify JWT signatures and expiration.
- Validate authorization for every sensitive socket event.
- Never trust client-provided sender IDs.
- Restrict room membership.
- Validate message length and payload structure.
- Apply rate limits to sensitive events.
- Use HTTPS and WSS in production.
- Avoid logging access tokens or private messages.
- Handle token expiration and reconnect authentication.

---

## 16. Handling Socket.IO Errors and Acknowledgements

Socket.IO supports acknowledgements so the sender can know whether an event was processed.

### Client

```js
socket.emit(
  "send-message",
  {
    conversationId: "CONVERSATION_ID",
    text: "Hello",
  },
  (response) => {
    console.log(response);
  }
);
```

### Server

```js
socket.on("send-message", async (data, callback) => {
  try {
    // Validate and save message.

    callback({
      success: true,
      message: "Message saved",
    });
  } catch (error) {
    callback({
      success: false,
      message: "Unable to send message",
    });
  }
});
```

For production code, validate that `callback` is a function and avoid returning internal error details.

### Acknowledgement timeout

```js
socket.timeout(5000).emit("send-message", data, (error, response) => {
  if (error) {
    console.log("Server did not acknowledge in time");
    return;
  }

  console.log(response);
});
```

An acknowledgement confirms that the server handler responded. It does not automatically guarantee that every recipient received or read the message.

---

## 17. Scaling Real-time Applications

A single Node.js server can handle multiple socket connections, but larger applications may need multiple server instances.

### The problem

```text
             Load Balancer
                   |
          +--------+--------+
          |                 |
          v                 v
      Server 1           Server 2
          |                 |
       User A             User B
```

If User A connects to Server 1 and User B connects to Server 2, a message emitted only on Server 1 may not reach User B.

### Solution: Redis Adapter

Socket.IO provides a Redis adapter that allows multiple server instances to exchange events.

Install:

```bash
npm install @socket.io/redis-adapter redis
```

Example:

```js
const { createClient } = require("redis");
const { createAdapter } = require("@socket.io/redis-adapter");

const pubClient = createClient({
  url: process.env.REDIS_URL,
});

const subClient = pubClient.duplicate();

async function configureSocketAdapter(io) {
  await Promise.all([
    pubClient.connect(),
    subClient.connect(),
  ]);

  io.adapter(createAdapter(pubClient, subClient));
}
```

Call `configureSocketAdapter(io)` during server startup and wait for it to finish before accepting traffic.

### Why Redis?

- Share events across server instances.
- Support distributed room broadcasting.
- Maintain shared presence information.
- Support scalable real-time systems.

**Important:** A Redis adapter distributes Socket.IO events; it does not automatically persist chat history or guarantee message delivery. Keep durable messages in your database.

---

## 18. WebSocket and Socket.IO Best Practices

1. Use HTTPS/WSS in production.
2. Authenticate every connection.
3. Authorize every sensitive event.
4. Validate all incoming payloads.
5. Restrict room membership.
6. Store important messages in a database.
7. Implement reconnect handling.
8. Handle multiple devices per user.
9. Use Redis when scaling across instances.
10. Add rate limiting for message events.
11. Handle socket disconnections properly.
12. Avoid sending private data through global broadcasts.
13. Implement pagination for chat history.
14. Monitor active connections and event failures.
15. Use acknowledgements for important operations.

---

## 19. Practical Projects

### Beginner Projects

**Project 1: Live Notification System**
- Create a Socket.IO server.
- Connect multiple clients.
- Send notifications from server to clients.
- Broadcast announcements.

**Project 2: Live Group Chat**
- Join chat rooms.
- Send messages to room members.
- Leave rooms.
- Show connected users.

### Intermediate Projects

**Project 3: Private Chat Application**
- User authentication.
- One-to-one messaging.
- Store messages in MongoDB.
- Online/offline status.
- Typing indicators.
- Message history.

**Project 4: Real-time Admin Dashboard**
- Live user count.
- Live order updates.
- Real-time notifications.
- Admin-only namespace.
- Role-based event access.

### Advanced Project

**Project 5: WhatsApp-like Chat Application**

Features:

- User registration and login.
- JWT authentication.
- One-to-one conversations.
- Group conversations.
- Real-time messaging.
- Message history in MongoDB.
- Online/offline status.
- Typing indicators.
- Message delivery status.
- Read receipts.
- Real-time notifications.
- Image/file sharing.
- Pagination.
- Redis adapter for multiple server instances.

Recommended stack:

```text
Frontend: React / Next.js
Backend: Node.js + Express
Real-time: Socket.IO
Database: MongoDB + Mongoose
Authentication: JWT
Scaling: Redis
Deployment: Vercel + Render / VPS
```

---

## 20. Interview Questions and Answers

**Q1. What is a real-time application?**

An application that exchanges information between clients and servers immediately as events occur, without requiring repeated manual refreshes.

**Q2. What is WebSocket?**

WebSocket is a full-duplex communication protocol that allows a client and server to exchange data over a persistent connection.

**Q3. What is the difference between HTTP and WebSocket?**

HTTP primarily follows a request-response model, while WebSocket supports two-way communication over a persistent connection.

**Q4. What is Socket.IO?**

Socket.IO is a real-time communication library that provides events, rooms, namespaces, reconnection, broadcasting, and acknowledgements.

**Q5. Is Socket.IO the same as WebSocket?**

No. Socket.IO is a higher-level library with its own protocol. It can use WebSocket as a transport but is not wire-compatible with a plain WebSocket server.

**Q6. What is broadcasting?**

Sending an event to multiple connected clients.

**Q7. What is the difference between `io.emit()` and `socket.emit()`?**

`io.emit()` sends an event to all connected sockets in the relevant namespace, while `socket.emit()` sends an event only to the current socket.

**Q8. What does `socket.broadcast.emit()` do?**

It sends an event to all other connected sockets in the namespace, excluding the sender.

**Q9. What are rooms?**

Rooms are logical groups of sockets used to send events to selected clients.

**Q10. What are namespaces?**

Namespaces provide separate communication channels within a Socket.IO server.

**Q11. What is the difference between rooms and namespaces?**

Namespaces separate communication channels; rooms group sockets within a namespace.

**Q12. How do you implement private messaging?**

Authenticate users, assign each user a private room, validate the receiver, save the message, and emit it to the receiver's room.

**Q13. How do you track online users?**

Track active socket connections against authenticated user IDs and remove connections on disconnect. Use a shared store for multiple server instances.

**Q14. Why use MongoDB with Socket.IO?**

Socket.IO handles real-time delivery, while MongoDB stores persistent data such as messages, conversations, and notifications.

**Q15. What is a Redis adapter?**

It allows multiple Socket.IO server instances to communicate and broadcast events across instances.

**Q16. What is a typing indicator?**

A real-time event that tells other conversation members that a user is typing.

**Q17. What is a Socket.IO acknowledgement?**

A callback-based response that lets the sender know that the receiving event handler processed or responded to an event.

**Q18. How do you authenticate Socket.IO connections?**

Use Socket.IO middleware to verify a token or session before allowing the connection.

**Q19. What happens when a user disconnects?**

The server receives a disconnect event, allowing it to clean up socket state and update presence information.

**Q20. Can Socket.IO work across multiple Node.js servers?**

Yes. Use a compatible adapter such as the Redis adapter and configure deployment routing appropriately.

---

## 21. Practice Assignments

### Beginner

- [ ] Create a basic WebSocket server.
- [ ] Connect a browser client.
- [ ] Send messages from client to server.
- [ ] Build a Socket.IO server.
- [ ] Broadcast an announcement to all clients.

### Intermediate

- [ ] Create chat rooms.
- [ ] Implement private messaging.
- [ ] Implement online/offline status.
- [ ] Create real-time notifications.
- [ ] Implement typing indicators.

### Advanced

- [ ] Add JWT authentication to Socket.IO.
- [ ] Store messages in MongoDB.
- [ ] Implement delivery and read receipts.
- [ ] Support multiple devices per user.
- [ ] Integrate Redis adapter.
- [ ] Build a complete real-time chat application.

---

## 22. Quick Revision Cheat Sheet

| Concept | Meaning |
|---|---|
| WebSocket | Full-duplex communication protocol |
| Socket.IO | Real-time event communication library |
| `emit()` | Send an event |
| `on()` | Listen for an event |
| `io.emit()` | Broadcast to all sockets in namespace |
| `socket.emit()` | Send to current socket |
| `socket.broadcast.emit()` | Send to everyone except sender |
| `socket.join()` | Join a room |
| `socket.leave()` | Leave a room |
| `io.to()` | Target a room |
| `io.of()` | Create/access a namespace |
| `disconnect` | Socket disconnection event |
| Redis Adapter | Cross-server event distribution |
| Acknowledgement | Confirm event handler response |

### Important code patterns

```js
// Connection
io.on("connection", (socket) => {
  console.log(socket.id);
});

// Send event to one socket
socket.emit("event", data);

// Receive event
socket.on("event", (data) => {
  console.log(data);
});

// Broadcast to everyone
io.emit("event", data);

// Broadcast except sender
socket.broadcast.emit("event", data);

// Join room
socket.join("room-1");

// Send to room
io.to("room-1").emit("event", data);

// Leave room
socket.leave("room-1");

// Create namespace
const chat = io.of("/chat");
```

---

## 23. Module Completion Checklist

You should be able to:

- [ ] Explain real-time applications.
- [ ] Explain WebSocket architecture.
- [ ] Create a WebSocket server.
- [ ] Explain WebSocket vs Socket.IO.
- [ ] Install and configure Socket.IO.
- [ ] Send and receive events.
- [ ] Implement broadcasting.
- [ ] Create and manage rooms.
- [ ] Create namespaces.
- [ ] Implement private messaging.
- [ ] Track online/offline users.
- [ ] Build real-time notifications.
- [ ] Authenticate socket connections.
- [ ] Store chat messages in MongoDB.
- [ ] Understand Redis-based scaling.
- [ ] Design a complete chat application.

**Module 12 is complete when you can build a basic authenticated chat application with persistent message history and real-time delivery using Node.js, Express, MongoDB, and Socket.IO.**