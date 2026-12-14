 
# Module 8: Database Integration

## 1. What Is a Database?

A database is an organized collection of data that allows applications to store, retrieve, update, and delete information.

For example, consider a student management application.

It may store:

- Student name
- Email
- Registration number
- Department
- Semester
- Marks

Without a database, data stored in JavaScript variables disappears when the server restarts.

A database provides persistent storage.

### Database vs File System vs JavaScript Variables

| Feature | JavaScript Variable | File System | Database |
|---|---|---|---|
| Stores data | Yes | Yes | Yes |
| Permanent storage | No | Yes | Yes |
| Search and filtering | Manual | Manual | Efficient |
| Relationships | Manual | Manual | Supported |
| Multiple users | Difficult | Limited | Designed for it |
| Best use | Temporary data | Files and documents | Application data |

### How a Backend Uses a Database

Typical request flow:

1. Client sends an HTTP request.
2. Express receives the request.
3. Controller processes the request.
4. Mongoose communicates with MongoDB.
5. MongoDB performs the operation.
6. Backend sends the response.

---

## 2. SQL vs NoSQL

Databases are commonly divided into two categories.

### SQL Databases

SQL stands for Structured Query Language.

SQL databases store information in tables containing rows and columns.

Examples:

- PostgreSQL
- MySQL
- SQLite
- Microsoft SQL Server

Example: Students table

| id | name | email | department |
|---|---|---|---|
| 1 | Rahul | rahul@gmail.com | EEE |
| 2 | Aman | aman@gmail.com | CSE |

SQL databases generally use predefined schemas and relationships through primary and foreign keys.

### NoSQL Databases

NoSQL databases use different data models instead of the traditional relational table structure.

Examples:

- MongoDB
- Redis
- Cassandra
- CouchDB

MongoDB stores information in documents, usually using BSON (Binary JSON).

Example MongoDB document:

```json
{
  "_id": "65f123abc",
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "department": "EEE",
  "skills": ["JavaScript", "Node.js", "MongoDB"]
}
```

### SQL vs NoSQL Comparison

| Feature | SQL | NoSQL |
|---|---|---|
| Structure | Tables | Documents, key-value, etc. |
| Schema | Usually predefined | Often flexible |
| Relationships | Foreign keys and joins | References or embedded documents |
| Query language | SQL | Database-specific APIs |
| Examples | PostgreSQL, MySQL | MongoDB, Redis |
| Common use | Financial and relational systems | Flexible application data |

**Important:** NoSQL does not mean there is no structure. MongoDB collections can have validation rules and Mongoose schemas.

### When to Use Which?

Use SQL when:
- Data has complex relationships.
- Strong relational constraints are important.
- Your application needs complex relational queries.

Use MongoDB when:
- Data naturally fits document structures.
- You need flexible document models.
- Your application frequently works with nested JSON-like data.

Neither is universally better. Choose based on application requirements.

---

## 3. MongoDB Fundamentals

MongoDB is a document-oriented NoSQL database.

It stores data in BSON documents.

### Important MongoDB Terms

| MongoDB | Meaning |
|---|---|
| Database | Container for collections |
| Collection | Group of documents |
| Document | Individual record |
| Field | Key-value pair |
| `_id` | Unique document identifier |
| BSON | Binary representation of JSON-like data |

### Database Structure

```text
MongoDB Server
    |
    └── Database: college
            |
            ├── Collection: students
            |       ├── Document 1
            |       ├── Document 2
            |       └── Document 3
            |
            └── Collection: teachers
                    ├── Document 1
                    └── Document 2
```

### Example Document

```json
{
  "_id": "65f123abc",
  "name": "Madhu",
  "age": 22,
  "department": "EEE",
  "skills": ["Node.js", "React", "MongoDB"],
  "isActive": true
}
```

### MongoDB Shell Commands

```javascript
// Show databases
show dbs

// Create or switch database
use college

// Show collections
show collections

// Insert document
db.students.insertOne({
  name: "Rahul",
  department: "EEE"
})

// Read documents
db.students.find()

// Find one document
db.students.findOne({ name: "Rahul" })

// Update document
db.students.updateOne(
  { name: "Rahul" },
  { $set: { department: "CSE" } }
)

// Delete document
db.students.deleteOne({ name: "Rahul" })
```

---

## 4. MongoDB Atlas

MongoDB Atlas is a cloud-based MongoDB database service.

Instead of installing and managing MongoDB on your own computer, you can create a database hosted in the cloud.

### Why Use MongoDB Atlas?

- Cloud database hosting.
- Accessible from different environments.
- Automated backups on supported plans.
- Monitoring and database management.
- Easy integration with Node.js applications.
- Free-tier options subject to current plan limits.

### Creating a MongoDB Atlas Database

1. Visit https://www.mongodb.com/atlas.
2. Create an account.
3. Create a project.
4. Create a database deployment.
5. Create a database user.
6. Configure Network Access.
7. Open the Connect section.
8. Select Drivers.
9. Choose Node.js.
10. Copy the connection string.

Example connection string:

```text
mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/college
```

### Important Security Rules

- Never share your database password.
- Never upload `.env` files to GitHub.
- Do not expose your MongoDB URI in frontend code.
- Restrict Network Access appropriately.
- Use a database user with only the permissions it needs.

---

## 5. Connecting MongoDB with Node.js

There are two common ways to connect Node.js with MongoDB:

1. MongoDB Native Driver
2. Mongoose

### Step 1: Install MongoDB Driver

```bash
npm install mongodb
```

### Step 2: Create a Connection

```javascript
import { MongoClient } from "mongodb";

const uri = process.env.MONGODB_URI;

const client = new MongoClient(uri);

async function connectDB() {
  try {
    await client.connect();

    console.log("MongoDB Connected");

    return client.db("college");
  } catch (error) {
    console.error("Database connection failed:", error);
    throw error;
  }
}

export default connectDB;
```

The native driver provides direct access to MongoDB operations.

For most structured Node.js applications, developers often use Mongoose as an Object Data Modeling (ODM) library.

---

## 6. Mongoose

Mongoose is an Object Data Modeling (ODM) library for MongoDB and Node.js.

It provides:

- Schema definitions.
- Models.
- Validation.
- Middleware and hooks.
- Query helpers.
- Relationships through references.
- Easier interaction with MongoDB documents.

### Install Mongoose

```bash
npm install mongoose
```

### Mongoose vs MongoDB Driver

| MongoDB Driver | Mongoose |
|---|---|
| Official MongoDB Node.js driver | Third-party ODM |
| Direct database operations | Schema-based modeling |
| No built-in Mongoose schemas | Supports schemas |
| More direct control | Higher-level abstractions |
| Manual validation is common | Built-in schema validation |

---

## 7. Connecting MongoDB Using Mongoose

### Step 1: Create `.env`

```env
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/college
```

Install dotenv:

```bash
npm install dotenv
```

### Step 2: Create `config/db.js`

```javascript
import mongoose from "mongoose";

const connectDB = async () => {
  try {
    const connection = await mongoose.connect(
      process.env.MONGODB_URI
    );

    console.log(`MongoDB Connected: ${connection.connection.host}`);
  } catch (error) {
    console.error("MongoDB connection error:", error.message);
    process.exit(1);
  }
};

export default connectDB;
```

### Step 3: Configure `server.js`

```javascript
import express from "express";
import dotenv from "dotenv";
import connectDB from "./config/db.js";

dotenv.config();

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.send("API is running");
});

const startServer = async () => {
  await connectDB();

  app.listen(process.env.PORT, () => {
    console.log(`Server running on port ${process.env.PORT}`);
  });
};

startServer();
```

**Why connect before starting the server?**

This prevents the application from accepting normal API requests before the database connection is ready.

---

## 8. Schema and Models

### What Is a Schema?

A schema defines the structure, types, and validation rules for documents in a MongoDB collection.

### What Is a Model?

A model is a Mongoose object created from a schema. It provides methods to interact with the corresponding MongoDB collection.

### Relationship

```text
Schema
  |
  | mongoose.model()
  |
  v
Model
  |
  | Database operations
  |
  v
MongoDB Collection
```

### Create a Student Schema

Create `models/Student.js`:

```javascript
import mongoose from "mongoose";

const studentSchema = new mongoose.Schema({
  name: String,
  email: String,
  age: Number,
  department: String
});

const Student = mongoose.model("Student", studentSchema);

export default Student;
```

Mongoose automatically manages the `_id` field.

By default, it also adds `createdAt` and `updatedAt` only when timestamps are enabled.

### Enable Timestamps

```javascript
const studentSchema = new mongoose.Schema(
  {
    name: String,
    email: String
  },
  {
    timestamps: true
  }
);
```

Now documents include:

```javascript
{
  createdAt: "...",
  updatedAt: "..."
}
```

---

## 9. CRUD Operations

CRUD stands for:

- Create
- Read
- Update
- Delete

These are the four basic database operations.

### A. Create

Insert a new document.

```javascript
const student = await Student.create({
  name: "Rahul",
  email: "rahul@gmail.com",
  age: 21,
  department: "EEE"
});
```

Alternative:

```javascript
const student = new Student({
  name: "Aman",
  email: "aman@gmail.com"
});

await student.save();
```

### B. Read

Find all documents:

```javascript
const students = await Student.find();
```

Find one document:

```javascript
const student = await Student.findOne({
  email: "rahul@gmail.com"
});
```

Find by ID:

```javascript
const student = await Student.findById(studentId);
```

### C. Update

Update one document:

```javascript
const updatedStudent = await Student.findByIdAndUpdate(
  studentId,
  { department: "CSE" },
  {
    new: true,
    runValidators: true
  }
);
```

Important options:

- `new: true` returns the updated document.
- `runValidators: true` runs applicable schema validators during the update.

### D. Delete

```javascript
const deletedStudent = await Student.findByIdAndDelete(studentId);
```

### CRUD Summary

| Operation | Mongoose Method |
|---|---|
| Create | `create()` |
| Read all | `find()` |
| Read one | `findOne()` |
| Read by ID | `findById()` |
| Update | `findByIdAndUpdate()` |
| Delete | `findByIdAndDelete()` |

---

## 10. Validation

Validation ensures that the data being stored follows the expected rules.

For example:

- Name should not be empty.
- Email should be valid.
- Age should be within an acceptable range.
- Password should meet minimum requirements.

### Mongoose Validation Example

```javascript
import mongoose from "mongoose";

const studentSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, "Name is required"],
    trim: true,
    minlength: 2,
    maxlength: 50
  },

  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    trim: true
  },

  age: {
    type: Number,
    min: 16,
    max: 60
  },

  department: {
    type: String,
    enum: ["EEE", "CSE", "ECE", "ME"]
  }
});

const Student = mongoose.model("Student", studentSchema);

export default Student;
```

### Important Validation Properties

| Property | Purpose |
|---|---|
| `required` | Field must exist |
| `minlength` | Minimum string length |
| `maxlength` | Maximum string length |
| `min` | Minimum number |
| `max` | Maximum number |
| `enum` | Allowed values |
| `match` | Regular expression validation |
| `trim` | Removes surrounding whitespace |
| `lowercase` | Converts string to lowercase |

### Important: `unique` Is Not a Validator

```javascript
email: {
  type: String,
  unique: true
}
```

`unique` creates a unique index. It is not a normal Mongoose validator.

If a duplicate email is inserted, MongoDB can return a duplicate-key error (`E11000`). Handle that error in your backend.

Always validate incoming request data on the server. Never trust frontend validation alone.

---

## 11. Relationships in MongoDB

Relationships connect documents that belong together.

Consider a college application:

- One department has many students.
- One student belongs to one department.
- One user can create many posts.

### Common Relationship Types

1. One-to-One
2. One-to-Many
3. Many-to-Many

### A. One-to-One

One user has one profile.

```javascript
{
  userId: "USER_ID",
  bio: "Backend Developer"
}
```

### B. One-to-Many

One teacher has many students.

```text
Teacher
  |
  ├── Student 1
  ├── Student 2
  └── Student 3
```

### C. Many-to-Many

One student can enroll in multiple courses, and one course can contain multiple students.

```text
Student 1 ─── Course 1
Student 1 ─── Course 2
Student 2 ─── Course 1
```

### Embedding vs Referencing

MongoDB supports two common ways to represent related data.

**Embedding:** Store related information inside one document.

```javascript
{
  name: "Rahul",
  address: {
    city: "Burla",
    state: "Odisha"
  }
}
```

**Referencing:** Store the ID of another document.

```javascript
{
  name: "Rahul",
  department: "DEPARTMENT_OBJECT_ID"
}
```

Use embedding when related data is usually accessed together and its size remains manageable.

Use referencing when data is shared across documents, grows independently, or needs separate management.

---

## 12. Referencing and Population

Population is a Mongoose feature that replaces a stored reference ID with the referenced document data.

### Department Model

```javascript
import mongoose from "mongoose";

const departmentSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true
  }
});

const Department = mongoose.model("Department", departmentSchema);

export default Department;
```

### Student Model

```javascript
import mongoose from "mongoose";

const studentSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true
  },

  department: {
    type: mongoose.Schema.Types.ObjectId,
    ref: "Department"
  }
});

const Student = mongoose.model("Student", studentSchema);

export default Student;
```

### Create Related Documents

```javascript
const department = await Department.create({
  name: "Electrical Engineering"
});

const student = await Student.create({
  name: "Rahul",
  department: department._id
});
```

### Without Populate

```javascript
const student = await Student.findById(studentId);
```

Example result:

```json
{
  "name": "Rahul",
  "department": "65f123abc"
}
```

### With Populate

```javascript
const student = await Student.findById(studentId)
  .populate("department");
```

Example result:

```json
{
  "name": "Rahul",
  "department": {
    "_id": "65f123abc",
    "name": "Electrical Engineering"
  }
}
```

### Select Specific Fields

```javascript
const student = await Student.findById(studentId)
  .populate("department", "name");
```

Population is useful for retrieving related data without manually querying each collection.

---

## 13. Indexing

An index improves the speed of database queries by allowing MongoDB to find documents more efficiently.

Without a suitable index, MongoDB may need to scan many documents.

### Example Without Index

```javascript
const student = await Student.findOne({
  email: "rahul@gmail.com"
});
```

If the collection is large and no suitable index exists, MongoDB may scan the collection.

### Create an Index

```javascript
studentSchema.index({ email: 1 });
```

- `1` means ascending index.
- `-1` means descending index.

### Unique Index

```javascript
studentSchema.index(
  { email: 1 },
  { unique: true }
);
```

### Compound Index

An index using multiple fields:

```javascript
studentSchema.index({
  department: 1,
  age: -1
});
```

### Check Query Performance

```javascript
const result = await Student.find({
  department: "EEE"
}).explain("executionStats");

console.log(result);
```

Look at fields such as:

- `executionStats`
- `totalDocsExamined`
- `totalKeysExamined`
- `executionTimeMillis`

### Important

Indexes improve reads but consume storage and add overhead to writes because indexes must also be maintained.

Do not create indexes on every field. Index fields used frequently in filtering, sorting, and lookups.

---

## 14. Aggregation Pipeline

Aggregation is used to process documents and calculate results.

It is useful for:

- Counting students by department.
- Calculating average marks.
- Grouping data.
- Generating reports.
- Performing complex data transformations.

### What Is an Aggregation Pipeline?

An aggregation pipeline consists of multiple stages.

Each stage processes documents and passes its output to the next stage.

```text
Documents
    |
    v
$match
    |
    v
$group
    |
    v
$sort
    |
    v
Final Result
```

### Important Aggregation Stages

| Stage | Purpose |
|---|---|
| `$match` | Filter documents |
| `$group` | Group documents |
| `$sort` | Sort documents |
| `$project` | Select or transform fields |
| `$limit` | Limit output |
| `$skip` | Skip documents |
| `$count` | Count documents |
| `$lookup` | Join collections |
| `$unwind` | Deconstruct arrays |

### Example: Count Students by Department

```javascript
const result = await Student.aggregate([
  {
    $group: {
      _id: "$department",
      totalStudents: {
        $sum: 1
      }
    }
  }
]);

console.log(result);
```

### Example: Filter and Sort

```javascript
const result = await Student.aggregate([
  {
    $match: {
      age: {
        $gte: 18
      }
    }
  },
  {
    $sort: {
      age: -1
    }
  },
  {
    $limit: 5
  }
]);
```

### Example: Average Age by Department

```javascript
const result = await Student.aggregate([
  {
    $group: {
      _id: "$department",
      averageAge: {
        $avg: "$age"
      },
      totalStudents: {
        $sum: 1
      }
    }
  }
]);
```

### Important Difference: `find()` vs `aggregate()`

| `find()` | `aggregate()` |
|---|---|
| Retrieves matching documents | Processes data through stages |
| Simple filtering | Complex transformations |
| Supports sort, limit, select | Supports grouping, joins, calculations |
| Returns Mongoose query results | Returns aggregation results |

Aggregation results are plain JavaScript objects, not hydrated Mongoose documents.

---

## 15. Pagination

Pagination divides a large dataset into smaller pages.

Instead of returning 10,000 students at once, the API returns a limited number of records per request.

### Example

```text
Page 1: Students 1–10
Page 2: Students 11–20
Page 3: Students 21–30
```

### Pagination Using `skip()` and `limit()`

```javascript
const page = 1;
const limit = 10;

const skip = (page - 1) * limit;

const students = await Student.find()
  .skip(skip)
  .limit(limit);
```

### Dynamic Pagination API

```javascript
export const getStudents = async (req, res) => {
  try {
    const page = Math.max(1, Number(req.query.page) || 1);
    const limit = Math.min(
      100,
      Math.max(1, Number(req.query.limit) || 10)
    );

    const skip = (page - 1) * limit;

    const students = await Student.find()
      .skip(skip)
      .limit(limit);

    const totalStudents = await Student.countDocuments();

    res.status(200).json({
      success: true,
      currentPage: page,
      totalPages: Math.ceil(totalStudents / limit),
      totalStudents,
      students
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: error.message
    });
  }
};
```

### Example API Requests

```text
GET /api/students?page=1&limit=10
GET /api/students?page=2&limit=10
GET /api/students?page=3&limit=20
```

### Skip-Limit vs Cursor Pagination

`skip()` and `limit()` are simple and suitable for many applications.

For very large datasets or frequently changing data, cursor-based pagination can be more efficient and stable.

Example:

```javascript
const students = await Student.find({
  _id: {
    $gt: lastStudentId
  }
})
.sort({ _id: 1 })
.limit(10);
```

This example assumes `_id` is the pagination cursor and results are sorted consistently.

---

## 16. Filtering and Sorting

Filtering allows users to retrieve documents matching specific conditions.

Sorting determines the order in which documents are returned.

### Filtering

Find students from EEE:

```javascript
const students = await Student.find({
  department: "EEE"
});
```

Find students older than 20:

```javascript
const students = await Student.find({
  age: {
    $gt: 20
  }
});
```

### Common MongoDB Query Operators

| Operator | Meaning |
|---|---|
| `$eq` | Equal |
| `$ne` | Not equal |
| `$gt` | Greater than |
| `$gte` | Greater than or equal |
| `$lt` | Less than |
| `$lte` | Less than or equal |
| `$in` | Matches any value in an array |
| `$nin` | Matches none of the values |
| `$and` | Logical AND |
| `$or` | Logical OR |

### Sorting

Ascending order:

```javascript
const students = await Student.find().sort({
  age: 1
});
```

Descending order:

```javascript
const students = await Student.find().sort({
  age: -1
});
```

Sort by department and then age:

```javascript
const students = await Student.find().sort({
  department: 1,
  age: -1
});
```

### Search Using Regex

```javascript
const students = await Student.find({
  name: {
    $regex: "rah",
    $options: "i"
  }
});
```

This searches for names containing the pattern, case-insensitively.

For large-scale text search, consider MongoDB text indexes or a dedicated search solution.

### Build a Dynamic Filtering API

```javascript
export const filterStudents = async (req, res) => {
  try {
    const {
      department,
      minAge,
      maxAge,
      sortBy = "createdAt",
      order = "desc"
    } = req.query;

    const filter = {};

    if (department) {
      filter.department = department;
    }

    if (minAge || maxAge) {
      filter.age = {};

      if (minAge) {
        filter.age.$gte = Number(minAge);
      }

      if (maxAge) {
        filter.age.$lte = Number(maxAge);
      }
    }

    const allowedSortFields = [
      "name",
      "age",
      "createdAt"
    ];

    const safeSortBy = allowedSortFields.includes(sortBy)
      ? sortBy
      : "createdAt";

    const sortOrder = order === "asc" ? 1 : -1;

    const students = await Student.find(filter)
      .sort({
        [safeSortBy]: sortOrder
      });

    res.status(200).json({
      success: true,
      count: students.length,
      students
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: error.message
    });
  }
};
```

### Example Requests

```text
GET /api/students?department=EEE

GET /api/students?minAge=18&maxAge=25

GET /api/students?sortBy=age&order=asc

GET /api/students?department=EEE&minAge=18&sortBy=age&order=desc
```

**Security note:** Never directly pass arbitrary user-controlled MongoDB query objects into your database operations. Validate and allowlist filter fields, sort fields, and operators.

---

# 17. Complete Mini Project: Student Management API

Now combine the concepts into one practical backend.

### Features

- Create students.
- Get all students.
- Get student by ID.
- Update student.
- Delete student.
- Validate student information.
- Filter by department.
- Sort by age.
- Paginate results.

### Project Structure

```text
student-management-api/
│
├── config/
│   └── db.js
│
├── controllers/
│   └── studentController.js
│
├── models/
│   └── Student.js
│
├── routes/
│   └── studentRoutes.js
│
├── .env
├── .gitignore
├── server.js
└── package.json
```

### Install Dependencies

```bash
npm init -y

npm install express mongoose dotenv

npm install --save-dev nodemon
```

### package.json

```json
{
  "type": "module",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  }
}
```

### config/db.js

```javascript
import mongoose from "mongoose";

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGODB_URI);
    console.log("MongoDB Connected");
  } catch (error) {
    console.error(error.message);
    process.exit(1);
  }
};

export default connectDB;
```

### models/Student.js

```javascript
import mongoose from "mongoose";

const studentSchema = new mongoose.Schema(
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

    age: {
      type: Number,
      required: true,
      min: 16
    },

    department: {
      type: String,
      required: true,
      enum: ["EEE", "CSE", "ECE", "ME"]
    }
  },
  {
    timestamps: true
  }
);

const Student = mongoose.model("Student", studentSchema);

export default Student;
```

### controllers/studentController.js

```javascript
import Student from "../models/Student.js";

// Create Student
export const createStudent = async (req, res) => {
  try {
    const student = await Student.create(req.body);

    res.status(201).json({
      success: true,
      student
    });
  } catch (error) {
    res.status(400).json({
      success: false,
      message: error.message
    });
  }
};

// Get All Students
export const getStudents = async (req, res) => {
  try {
    const page = Math.max(1, Number(req.query.page) || 1);
    const limit = Math.min(100, Math.max(1, Number(req.query.limit) || 10));
    const skip = (page - 1) * limit;

    const filter = {};

    if (req.query.department) {
      filter.department = req.query.department;
    }

    const students = await Student.find(filter)
      .sort({ createdAt: -1 })
      .skip(skip)
      .limit(limit);

    const total = await Student.countDocuments(filter);

    res.status(200).json({
      success: true,
      page,
      totalPages: Math.ceil(total / limit),
      total,
      students
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: error.message
    });
  }
};

// Get Student By ID
export const getStudentById = async (req, res) => {
  try {
    const student = await Student.findById(req.params.id);

    if (!student) {
      return res.status(404).json({
        success: false,
        message: "Student not found"
      });
    }

    res.status(200).json({
      success: true,
      student
    });
  } catch (error) {
    res.status(400).json({
      success: false,
      message: "Invalid student ID"
    });
  }
};

// Update Student
export const updateStudent = async (req, res) => {
  try {
    const student = await Student.findByIdAndUpdate(
      req.params.id,
      req.body,
      {
        new: true,
        runValidators: true
      }
    );

    if (!student) {
      return res.status(404).json({
        success: false,
        message: "Student not found"
      });
    }

    res.status(200).json({
      success: true,
      student
    });
  } catch (error) {
    res.status(400).json({
      success: false,
      message: error.message
    });
  }
};

// Delete Student
export const deleteStudent = async (req, res) => {
  try {
    const student = await Student.findByIdAndDelete(req.params.id);

    if (!student) {
      return res.status(404).json({
        success: false,
        message: "Student not found"
      });
    }

    res.status(200).json({
      success: true,
      message: "Student deleted successfully"
    });
  } catch (error) {
    res.status(400).json({
      success: false,
      message: "Invalid student ID"
    });
  }
};
```

### routes/studentRoutes.js

```javascript
import express from "express";

import {
  createStudent,
  getStudents,
  getStudentById,
  updateStudent,
  deleteStudent
} from "../controllers/studentController.js";

const router = express.Router();

router.post("/", createStudent);
router.get("/", getStudents);
router.get("/:id", getStudentById);
router.put("/:id", updateStudent);
router.delete("/:id", deleteStudent);

export default router;
```

### server.js

```javascript
import express from "express";
import dotenv from "dotenv";

import connectDB from "./config/db.js";
import studentRoutes from "./routes/studentRoutes.js";

dotenv.config();

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.json({
    message: "Student Management API"
  });
});

app.use("/api/students", studentRoutes);

const startServer = async () => {
  await connectDB();

  app.listen(process.env.PORT || 5000, () => {
    console.log("Server running");
  });
};

startServer();
```

### .env

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
```

### .gitignore

```text
node_modules/
.env
```

### Run the Project

```bash
npm run dev
```

### API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/students` | Create student |
| GET | `/api/students` | Get all students |
| GET | `/api/students/:id` | Get one student |
| PUT | `/api/students/:id` | Update student |
| DELETE | `/api/students/:id` | Delete student |

Example POST body:

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "age": 21,
  "department": "EEE"
}
```

---

# 18. Important Interview Questions

### Beginner Level

**1. What is a database?**

A database is an organized collection of data that can be stored, accessed, updated, and managed efficiently.

**2. What is MongoDB?**

MongoDB is a NoSQL document database that stores data in BSON documents.

**3. What is the difference between SQL and NoSQL?**

SQL databases generally store data in relational tables, while NoSQL databases support models such as documents, key-value pairs, and wide-column structures.

**4. What is MongoDB Atlas?**

MongoDB Atlas is a cloud-based database service for hosting and managing MongoDB deployments.

**5. What is Mongoose?**

Mongoose is an ODM library that provides schema-based modeling and database interaction for MongoDB in Node.js.

### Intermediate Level

**6. What is a schema?**

A schema defines document structure, field types, and validation rules.

**7. What is a model?**

A model is created from a Mongoose schema and provides methods for database operations.

**8. What is the difference between `find()` and `findOne()`?**

`find()` returns all matching documents, while `findOne()` returns the first matching document.

**9. What is the difference between `save()` and `create()`?**

`save()` saves a document instance, while `create()` creates and saves a document in one operation.

**10. What is population in Mongoose?**

Population replaces referenced ObjectIds with data from the referenced collection.

**11. What is indexing?**

Indexing improves query performance by allowing MongoDB to locate matching documents more efficiently.

**12. What is aggregation?**

Aggregation processes documents through stages to filter, group, sort, and transform data.

### Advanced Level

**13. What is the difference between embedding and referencing?**

Embedding stores related data inside a document, while referencing stores the ID of another document.

**14. What is a compound index?**

A compound index is an index created on multiple fields.

**15. What is pagination?**

Pagination divides a large result set into smaller pages using techniques such as skip-limit or cursor pagination.

**16. What is the difference between `PUT` and `PATCH`?**

PUT generally replaces a resource, while PATCH applies partial updates.

**17. What is the purpose of `runValidators: true`?**

It enables applicable schema validators during Mongoose update operations.

**18. Is `unique: true` a validator?**

No. It creates a unique index. Duplicate values can produce MongoDB duplicate-key errors.

**19. What is `$lookup`?**

`$lookup` is an aggregation stage used to perform a left outer join with another collection.

**20. Why should database credentials be stored in `.env`?**

To keep sensitive configuration out of source code and reduce the risk of exposing credentials.

---

# 19. Practical Assignments

## Beginner

- [ ] Connect MongoDB Atlas with Node.js.
- [ ] Create a Student schema.
- [ ] Insert five student records.
- [ ] Retrieve all students.
- [ ] Retrieve one student using ID.
- [ ] Update student information.
- [ ] Delete a student.
- [ ] Add validation to the schema.

## Intermediate

- [ ] Create a Teacher model.
- [ ] Create a Department model.
- [ ] Connect students with departments using references.
- [ ] Use populate to retrieve department details.
- [ ] Implement filtering by department.
- [ ] Implement sorting by age.
- [ ] Implement pagination.
- [ ] Create a unique index on email.

## Advanced

- [ ] Create a course enrollment system.
- [ ] Implement many-to-many relationships.
- [ ] Use aggregation to count students by department.
- [ ] Calculate average age by department.
- [ ] Implement search and multiple filters.
- [ ] Analyze query performance using `explain()`.
- [ ] Implement cursor-based pagination.
- [ ] Handle duplicate-key and validation errors properly.

---

# 20. Quick Revision Cheat Sheet

| Concept | Important Syntax |
|---|---|
| Connect MongoDB | `mongoose.connect()` |
| Create Schema | `new mongoose.Schema()` |
| Create Model | `mongoose.model()` |
| Create Document | `Model.create()` |
| Save Document | `document.save()` |
| Read All | `Model.find()` |
| Read One | `Model.findOne()` |
| Read By ID | `Model.findById()` |
| Update | `Model.findByIdAndUpdate()` |
| Delete | `Model.findByIdAndDelete()` |
| Populate | `.populate()` |
| Sort | `.sort()` |
| Pagination | `.skip().limit()` |
| Count | `Model.countDocuments()` |
| Aggregation | `Model.aggregate()` |
| Index | `schema.index()` |

### MongoDB Query Operators

```javascript
$eq    // Equal
$ne    // Not equal
$gt    // Greater than
$gte   // Greater than or equal
$lt    // Less than
$lte   // Less than or equal
$in    // Match any value
$nin   // Match none
$and   // Logical AND
$or    // Logical OR
```

### Aggregation Operators

```javascript
$match     // Filter
$group     // Group documents
$sort      // Sort
$project   // Select or transform fields
$limit     // Limit results
$skip      // Skip results
$count     // Count results
$lookup    // Join collections
$unwind    // Deconstruct arrays
$sum       // Sum values
$avg       // Calculate average
```

---

# 21. Module 8 Completion Checklist

Before moving to the next module, make sure you can:

- [ ] Explain SQL vs NoSQL.
- [ ] Explain MongoDB database, collection, and document.
- [ ] Create a MongoDB Atlas database.
- [ ] Connect MongoDB with Node.js.
- [ ] Use Mongoose.
- [ ] Create schemas and models.
- [ ] Perform all CRUD operations.
- [ ] Implement schema validation.
- [ ] Understand embedding and referencing.
- [ ] Use populate.
- [ ] Create and understand indexes.
- [ ] Write aggregation pipelines.
- [ ] Implement pagination.
- [ ] Implement filtering and sorting.
- [ ] Build a complete MongoDB-backed REST API.

**Final Practical Goal:** Build a Student Management REST API using Express.js, MongoDB Atlas, and Mongoose with CRUD, validation, relationships, filtering, sorting, and pagination.