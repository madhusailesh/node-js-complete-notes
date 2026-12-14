# Module 14: Deployment & DevOps

A comprehensive practical guide to deploying, testing, managing, and maintaining production-ready Node.js applications.

## Module Overview

Writing backend code is only one part of software development. A professional developer should also understand how to manage dependencies, configure environments, run applications in production, containerize applications, deploy them to cloud platforms, automate testing, and monitor application performance.

This module covers the complete journey from local development to production deployment.

### Topics Covered

1. npm scripts
2. package.json
3. package-lock.json
4. npm dependencies
5. Semantic versioning
6. Node.js environment configuration
7. Docker fundamentals
8. Dockerizing Node.js
9. Deploying on Render
10. Deploying on AWS
11. Production environment variables
12. PM2
13. CI/CD
14. Monitoring and debugging
15. Testing with Node.js Test Runner and Jest
16. Integration testing
17. API testing with Postman

---

# 1. npm Scripts

## What are npm scripts?

npm scripts are custom commands defined inside the `scripts` section of `package.json`.

They allow developers to execute frequently used development and production tasks using simple commands.

Instead of repeatedly typing long commands, you can create shortcuts.

### Without npm scripts

```bash
node server.js
```

For development with Nodemon:

```bash
npx nodemon server.js
```

### With npm scripts

Inside `package.json`:

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  }
}
```

Run:

```bash
npm run dev
```

Or:

```bash
npm start
```

`start` is a special npm script and does not require `run`.

## 1.1 Common npm scripts

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "test": "node --test",
    "build": "echo \"Build step\"",
    "lint": "eslint .",
    "format": "prettier --write ."
  }
}
```

| Script | Purpose |
|---|---|
| `start` | Start application |
| `dev` | Start development server |
| `test` | Execute tests |
| `build` | Build application |
| `lint` | Check code quality |
| `format` | Format code |
| `clean` | Remove generated files |

The actual build command depends on your project. A plain Node.js application may not need a build step.

## 1.2 Execute npm scripts

```bash
npm run dev
npm start
npm test
npm run build
npm run lint
```

## 1.3 Passing arguments to npm scripts

Example:

```json
{
  "scripts": {
    "dev": "node --watch server.js"
  }
}
```

Run:

```bash
npm run dev
```

You can also pass arguments:

```bash
npm run test -- --watch
```

The `--` separates npm arguments from arguments passed to the underlying command.

## 1.4 Pre and post scripts

npm supports lifecycle scripts such as:

- `prestart`
- `start`
- `poststart`
- `pretest`
- `test`
- `posttest`

Example:

```json
{
  "scripts": {
    "pretest": "echo Preparing tests",
    "test": "node --test",
    "posttest": "echo Tests completed"
  }
}
```

### Interview Questions

**Q1. What are npm scripts?**

npm scripts are custom commands defined inside the `scripts` section of `package.json`. They automate common development and deployment tasks.

**Q2. What is the difference between `npm start` and `npm run dev`?**

`npm start` executes the `start` script, while `npm run dev` executes the `dev` script. Developers commonly configure `start` for production and `dev` for local development.

**Q3. Why use npm scripts?**

They simplify commands, standardize project workflows, and make it easier for other developers and CI/CD systems to run project tasks.

---

# 2. package.json

## What is package.json?

`package.json` is the main configuration and metadata file of a Node.js project.

It describes the project and its dependencies, scripts, package information, and other configuration.

When you create a Node.js project using:

```bash
npm init -y
```

npm generates a `package.json` file.

## 2.1 Example package.json

```json
{
  "name": "my-node-project",
  "version": "1.0.0",
  "description": "A Node.js backend application",
  "main": "server.js",
  "type": "commonjs",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "test": "node --test"
  },
  "keywords": [
    "node",
    "express",
    "backend"
  ],
  "author": "Developer",
  "license": "ISC",
  "dependencies": {
    "express": "^5.0.0",
    "mongoose": "^8.0.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0"
  }
}
```

Version numbers here are illustrative.

## 2.2 Important package.json properties

| Property | Purpose |
|---|---|
| `name` | Project/package name |
| `version` | Project version |
| `description` | Project description |
| `main` | Traditional package entry point |
| `type` | JavaScript module system |
| `scripts` | Custom commands |
| `dependencies` | Production dependencies |
| `devDependencies` | Development-only dependencies |
| `keywords` | Search keywords |
| `author` | Package author |
| `license` | License information |

## 2.3 CommonJS vs ES Modules

Node.js supports two main JavaScript module systems.

### CommonJS

```js
const express = require("express");

module.exports = express;
```

Set:

```json
{
  "type": "commonjs"
}
```

### ES Modules

```js
import express from "express";

export default express;
```

Set:

```json
{
  "type": "module"
}
```

You can also use `.cjs` for CommonJS and `.mjs` for ES modules.

### Interview Questions

**Q1. What is package.json?**

It is the main project manifest containing project metadata, scripts, dependency declarations, and configuration.

**Q2. What is the purpose of the `type` property?**

It controls how Node.js interprets `.js` files, especially whether they use CommonJS or ES module syntax.

**Q3. What is the difference between `main` and `scripts`?**

`main` traditionally identifies a package's entry point when another package imports it. `scripts` defines commands that npm can execute.

---

# 3. package-lock.json

## What is package-lock.json?

`package-lock.json` records the exact dependency tree installed for a project.

It contains information such as:

- Exact package versions.
- Dependency relationships.
- Resolved package locations.
- Integrity information.
- Lockfile metadata.

### Why do we need it?

Suppose your `package.json` contains:

```json
{
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

The caret (`^`) allows compatible newer versions within the same major version range.

Different developers installing dependencies at different times may otherwise resolve different versions.

`package-lock.json` records the actual resolved dependency tree to make installations more consistent.

## 3.1 Example package-lock.json

A simplified example:

```json
{
  "name": "my-node-project",
  "lockfileVersion": 3,
  "packages": {
    "": {
      "dependencies": {
        "express": "^5.0.0"
      }
    },
    "node_modules/express": {
      "version": "5.0.0",
      "resolved": "https://registry.npmjs.org/express/-/express-5.0.0.tgz"
    }
  }
}
```

Actual lockfiles contain much more metadata.

## 3.2 Important npm commands

Install dependencies:

```bash
npm install
```

Install exactly according to the lockfile:

```bash
npm ci
```

Update dependency versions within allowed ranges:

```bash
npm update
```

Check outdated packages:

```bash
npm outdated
```

### npm install vs npm ci

| Feature | npm install | npm ci |
|---|---|---|
| Main purpose | Install or modify dependencies | Clean, reproducible installation |
| Uses lockfile | Yes, when present | Yes |
| May update lockfile | Yes | No |
| Removes existing node_modules first | No | Yes |
| Requires lockfile consistency | No | Yes |
| Common usage | Local development | CI/CD and clean deployments |

**Important:** Commit `package-lock.json` for applications so developers and CI systems can use the same resolved dependency tree.

### Interview Questions

**Q1. What is package-lock.json?**

It is a lockfile that records the exact dependency versions and dependency tree installed by npm.

**Q2. Why should package-lock.json be committed to Git?**

It improves installation consistency across developer machines, testing environments, and production deployments.

**Q3. What is npm ci?**

It performs a clean installation based on the lockfile. It is commonly used in automated build and deployment pipelines.

**Q4. Should we manually edit package-lock.json?**

Generally, no. Use npm commands to update dependencies and regenerate the lockfile.

---

# 4. npm Dependencies

## What are dependencies?

Dependencies are external packages or libraries that your Node.js application requires.

For example, an Express backend needs the Express package.

```bash
npm install express
```

This installs Express and adds it to the `dependencies` section of `package.json`.

## 4.1 Types of dependencies

### A. dependencies

Packages required when the application runs in production.

Example:

```bash
npm install express mongoose jsonwebtoken bcrypt
```

Example:

```json
{
  "dependencies": {
    "express": "^5.0.0",
    "mongoose": "^8.0.0",
    "jsonwebtoken": "^9.0.0"
  }
}
```

### B. devDependencies

Packages required mainly during development, testing, or building.

Example:

```bash
npm install -D nodemon eslint prettier
```

Example:

```json
{
  "devDependencies": {
    "nodemon": "^3.0.0",
    "eslint": "^9.0.0",
    "prettier": "^3.0.0"
  }
}
```

### C. optionalDependencies

Packages that are optional. npm can continue installation even if an optional dependency fails to install.

```bash
npm install some-package --save-optional
```

### D. peerDependencies

Packages that declare compatibility with a host package provided by the consuming project.

They are common in reusable libraries and plugins.

Example:

A React component library may declare React as a peer dependency.

### E. bundledDependencies

Packages that are included in a published package distribution.

This is a less common package-publishing feature.

## 4.2 Useful npm commands

```bash
# Install package
npm install express

# Install development dependency
npm install -D nodemon

# Remove package
npm uninstall express

# Update packages
npm update

# Check installed packages
npm list

# Check outdated packages
npm outdated

# Check package details
npm view express version

# Check security advisories
npm audit

# Attempt compatible security fixes
npm audit fix
```

Avoid blindly applying forceful updates. Review breaking changes and test your application after dependency upgrades.

## 4.3 What is node_modules?

`node_modules` is the directory where npm installs project dependencies.

Example:

```text
my-project/
│
├── node_modules/
├── package.json
├── package-lock.json
└── server.js
```

It is generally not committed to Git because dependencies can be restored using the manifest and lockfile.

Add to `.gitignore`:

```gitignore
node_modules/
.env
logs/
coverage/
```

### Interview Questions

**Q1. What is the difference between dependencies and devDependencies?**

Dependencies are needed by the application at runtime. DevDependencies are primarily used for development, testing, linting, and building.

**Q2. What is node_modules?**

It is the directory where npm stores installed packages and their dependencies.

**Q3. What are peerDependencies?**

They specify packages that a library expects the consuming project to provide, usually within a compatible version range.

---

# 5. Semantic Versioning

## What is Semantic Versioning?

Semantic Versioning, also called SemVer, is a version-numbering system used to communicate the nature of changes in software.

A standard version has three parts:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.4.7
```

| Part | Meaning |
|---|---|
| 2 | Major version |
| 4 | Minor version |
| 7 | Patch version |

## 5.1 Major Version

A major version changes when incompatible or breaking changes are introduced.

Example:

```text
1.0.0 → 2.0.0
```

A function may change its parameters or behavior in a way that breaks existing code.

## 5.2 Minor Version

A minor version adds functionality in a backward-compatible way.

Example:

```text
1.2.0 → 1.3.0
```

A new feature is added without breaking existing functionality.

## 5.3 Patch Version

A patch version contains backward-compatible bug fixes.

Example:

```text
1.2.3 → 1.2.4
```

## 5.4 npm Version Range Symbols

| Symbol | Meaning |
|---|---|
| `^1.2.3` | Allows compatible updates below 2.0.0 |
| `~1.2.3` | Allows patch updates below 1.3.0 |
| `1.2.3` | Exact version |
| `*` | Any version |
| `>=1.2.3` | Version 1.2.3 or newer |

Examples:

```json
{
  "dependencies": {
    "express": "^5.0.0",
    "mongoose": "~8.0.0",
    "jsonwebtoken": "9.0.0"
  }
}
```

For packages below `1.0.0`, caret behavior is more restrictive. Always inspect the actual allowed version range.

## 5.5 Pre-release versions

Examples:

```text
2.0.0-alpha.1
2.0.0-beta.1
2.0.0-rc.1
```

Common meanings:

- Alpha: Early development.
- Beta: Feature testing.
- RC: Release candidate.

### Interview Questions

**Q1. What is Semantic Versioning?**

A versioning convention that uses MAJOR.MINOR.PATCH to communicate breaking changes, backward-compatible features, and bug fixes.

**Q2. What does the caret symbol mean in npm?**

It allows compatible updates without crossing the next major version boundary. For versions below 1.0.0, the range is more restrictive.

**Q3. Difference between `^` and `~`?**

`^` generally permits minor and patch updates within the same major version, while `~` generally permits patch updates within the same minor version.

---

# 6. Node.js Environment Configuration

## What is environment configuration?

Environment configuration allows an application to behave differently depending on where it is running.

Typical environments:

- Development.
- Testing.
- Staging.
- Production.

For example, your local application may connect to a development database, while the deployed application connects to a production database.

### Example

Development:

```text
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/devdb
```

Production:

```text
PORT=8080
NODE_ENV=production
MONGODB_URI=<production database connection>
```

Do not commit real credentials or secrets into Git.

## 6.1 process.env

Node.js exposes environment variables through `process.env`.

```js
console.log(process.env.NODE_ENV);
console.log(process.env.PORT);
```

Example:

```js
const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Server running on ${PORT}`);
});
```

## 6.2 Using dotenv

The dotenv package loads environment variables from a `.env` file into `process.env`.

Install:

```bash
npm install dotenv
```

Create `.env`:

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/mydb
JWT_SECRET=replace_with_a_long_random_secret
```

Load configuration early:

```js
require("dotenv").config();
```

For ES Modules:

```js
import "dotenv/config";
```

Then:

```js
const port = process.env.PORT;
const mongoURI = process.env.MONGODB_URI;
```

## 6.3 Environment-specific configuration

You may use:

```text
.env
.env.development
.env.test
.env.production
```

However, do not assume dotenv automatically loads every environment-specific file. Configure the correct file explicitly or use the deployment platform's environment variable settings.

A common approach is to keep a `.env.example` file containing variable names and safe placeholder values.

Example:

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=
JWT_SECRET=
REDIS_URL=
```

## 6.4 Validate required environment variables

Missing environment variables should cause an early startup error.

```js
const requiredVariables = [
  "MONGODB_URI",
  "JWT_SECRET",
];

for (const variable of requiredVariables) {
  if (!process.env[variable]) {
    throw new Error(
      `Missing environment variable: ${variable}`
    );
  }
}
```

### Interview Questions

**Q1. What is process.env?**

It is a Node.js object containing environment variables available to the running process.

**Q2. Why use environment variables?**

They separate configuration and secrets from application source code and allow different environments to use different settings.

**Q3. What is dotenv?**

A package that loads variables from a `.env` file into `process.env`.

**Q4. Should .env be pushed to GitHub?**

No. Real credentials and secrets should remain outside source control. Use `.gitignore` and configure production secrets in the deployment platform.

---

# 7. Docker Fundamentals

## What is Docker?

Docker is a platform used to build, package, and run applications inside containers.

A container includes the application and its required dependencies, allowing it to run consistently across different environments.

### Problem without Docker

Suppose your Node.js application works on your laptop but fails on another developer's machine.

Possible reasons:

- Different Node.js versions.
- Different operating systems.
- Missing dependencies.
- Different system libraries.
- Different environment configuration.

### Solution with Docker

Package the application into a Docker image.

The same image can then run in different environments with fewer environment-related differences.

## 7.1 What is a container?

A container is an isolated running instance of an image.

It contains the application process and the filesystem and runtime environment required by the application.

## 7.2 What is a Docker image?

A Docker image is a packaged, read-only template used to create containers.

Think of it as the application package from which containers are started.

## 7.3 Docker Architecture

```text
Developer
    |
    v
Dockerfile
    |
    v
Docker Build
    |
    v
Docker Image
    |
    v
Docker Container
    |
    v
Running Application
```

## 7.4 Important Docker Terms

| Term | Meaning |
|---|---|
| Dockerfile | Instructions for building an image |
| Image | Packaged application template |
| Container | Running instance of an image |
| Docker Engine | Builds and runs containers |
| Docker Hub | Public container image registry |
| Volume | Persistent or shared data storage |
| Network | Communication between containers |
| Port Mapping | Exposes container ports to the host |
| Docker Compose | Defines multi-container applications |

## 7.5 Important Docker Commands

Check Docker version:

```bash
docker --version
```

Download an image:

```bash
docker pull node:22-alpine
```

List images:

```bash
docker images
```

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

Run a container:

```bash
docker run hello-world
```

Stop a container:

```bash
docker stop CONTAINER_ID
```

Remove a container:

```bash
docker rm CONTAINER_ID
```

Remove an image:

```bash
docker rmi IMAGE_NAME
```

View logs:

```bash
docker logs CONTAINER_ID
```

Execute a command inside a running container:

```bash
docker exec -it CONTAINER_ID sh
```

### Interview Questions

**Q1. What is Docker?**

Docker is a platform that packages and runs applications in containers.

**Q2. What is the difference between an image and a container?**

An image is a packaged template. A container is a running instance created from that image.

**Q3. What problem does Docker solve?**

It improves environment consistency and simplifies application packaging, deployment, and isolation.

**Q4. Is Docker a virtual machine?**

No. Containers share the host operating system kernel, while traditional virtual machines run separate guest operating systems on virtualized hardware.

---

# 8. Dockerizing a Node.js Application

## What is Dockerizing?

Dockerizing means creating a Docker image for an application so it can run inside a container.

Let's Dockerize a simple Express backend.

### Project structure

```text
node-docker/
│
├── server.js
├── package.json
├── package-lock.json
├── Dockerfile
└── .dockerignore
```

## 8.1 Create the Express application

Install:

```bash
npm init -y
npm install express
```

Create `server.js`:

```js
const express = require("express");

const app = express();

app.get("/", (req, res) => {
  res.json({
    success: true,
    message: "Node.js application running inside Docker",
  });
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, "0.0.0.0", () => {
  console.log(`Server running on port ${PORT}`);
});
```

The `0.0.0.0` binding allows the application to accept connections from outside the container's loopback interface.

## 8.2 Create Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

ENV NODE_ENV=production

EXPOSE 3000

CMD ["node", "server.js"]
```

### Explanation of Dockerfile instructions

| Instruction | Meaning |
|---|---|
| `FROM` | Selects the base image |
| `WORKDIR` | Sets working directory |
| `COPY` | Copies files into image |
| `RUN` | Executes a command during image build |
| `ENV` | Sets environment variable |
| `EXPOSE` | Documents the container port |
| `CMD` | Defines the default container command |

`EXPOSE` does not publish a port by itself.

## 8.3 Create .dockerignore

```text
node_modules
.env
.git
.gitignore
npm-debug.log
coverage
```

This prevents unnecessary or sensitive files from being included in the Docker build context.

## 8.4 Build Docker Image

```bash
docker build -t my-node-app .
```

Explanation:

- `build` creates the image.
- `-t` assigns a name.
- `my-node-app` is the image name.
- `.` is the current build context.

## 8.5 Run the Container

```bash
docker run -p 3000:3000 my-node-app
```

Open:

```text
http://localhost:3000
```

## 8.6 Pass Environment Variables

```bash
docker run \
  -p 3000:3000 \
  -e NODE_ENV=production \
  my-node-app
```

For local testing, you can also use:

```bash
docker run --env-file .env -p 3000:3000 my-node-app
```

Do not bake production secrets into Docker images.

## 8.7 Docker Volumes

Volumes allow data to persist outside a container's writable filesystem.

Example:

```bash
docker volume create mongo-data
```

Run MongoDB with a named volume:

```bash
docker run -d \
  --name mongodb \
  -p 27017:27017 \
  -v mongo-data:/data/db \
  mongo
```

If the container is removed, the named volume can preserve database files.

## 8.8 Docker Compose

Docker Compose defines and manages applications made up of multiple services.

Example architecture:

```text
Node.js Application
        |
        v
Docker Network
    |       |
    v       v
 MongoDB   Redis
```

Create `compose.yaml`:

```yaml
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      PORT: 3000
      MONGODB_URI: mongodb://mongo:27017/mydb
      REDIS_URL: redis://redis:6379
    depends_on:
      - mongo
      - redis

  mongo:
    image: mongo:8
    volumes:
      - mongo-data:/data/db

  redis:
    image: redis:7-alpine

volumes:
  mongo-data:
```

Start:

```bash
docker compose up --build
```

Stop:

```bash
docker compose down
```

Stop and remove named volumes:

```bash
docker compose down -v
```

Be careful with `-v` because it deletes the named volumes and their persistent data.

### Important Docker Best Practices

- Use official, maintained base images.
- Use `.dockerignore`.
- Prefer reproducible dependency installation with `npm ci`.
- Run applications as a non-root user when practical.
- Do not include `.env` or secrets in the image.
- Use multi-stage builds when a build step requires extra tools.
- Keep images reasonably small.
- Add health checks where appropriate.
- Use persistent volumes for data that must survive container replacement.

### Interview Questions

**Q1. What is a Dockerfile?**

A text file containing instructions used to build a Docker image.

**Q2. What is Docker Compose?**

A tool for defining and managing multi-container applications using a YAML configuration file.

**Q3. What is port mapping?**

It maps a port on the host machine to a port inside a container, allowing external access.

**Q4. What is a Docker volume?**

A mechanism for storing data outside a container's writable layer so that data can persist beyond the container lifecycle.

**Q5. What is the purpose of .dockerignore?**

It excludes unnecessary and sensitive files from the Docker build context.

---

# 9. Deploying Node.js on Render

## What is Render?

Render is a cloud platform that allows developers to deploy applications, APIs, databases, and background workers.

It simplifies deployment by connecting to source control repositories and building applications automatically.

Common use cases:

- Node.js backend.
- Express REST APIs.
- Static websites.
- Background workers.
- Scheduled jobs.
- Managed databases.

## 9.1 Prepare Your Node.js Application

Example:

```text
my-backend/
│
├── server.js
├── package.json
├── package-lock.json
├── .gitignore
└── .env
```

Your server should listen on the port provided by the environment:

```js
const PORT = process.env.PORT || 3000;

app.listen(PORT, "0.0.0.0", () => {
  console.log(`Server running on ${PORT}`);
});
```

Do not assume production will always use port 3000.

## 9.2 Configure package.json

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  }
}
```

## 9.3 Push Project to GitHub

```bash
git init

git add .

git commit -m "Initial backend setup"

git branch -M main

git remote add origin YOUR_REPOSITORY_URL

git push -u origin main
```

Make sure `.env` is excluded from Git.

## 9.4 Deploy on Render

General deployment workflow:

1. Create or sign in to a Render account.
2. Connect your GitHub account.
3. Create a new Web Service.
4. Select your repository.
5. Choose the correct branch.
6. Set the build command.
7. Set the start command.
8. Configure environment variables.
9. Deploy the service.
10. Open the generated public URL.

Example settings:

| Setting | Value |
|---|---|
| Runtime | Node |
| Build Command | `npm ci` |
| Start Command | `npm start` |
| Branch | `main` |
| Environment | Production |

The exact options may vary with Render's current interface and project configuration.

## 9.5 Add Environment Variables

Example:

```text
NODE_ENV=production
MONGODB_URI=your_database_connection
JWT_SECRET=your_secret
```

Configure these in the service's environment settings rather than committing `.env`.

## 9.6 Test Deployment

Suppose Render provides:

```text
https://my-backend.onrender.com
```

Test:

```text
GET https://my-backend.onrender.com/
GET https://my-backend.onrender.com/api/v1/users
```

Use Postman or your frontend to verify the endpoints.

## 9.7 Common Deployment Problems

| Problem | Possible Cause |
|---|---|
| Application failed to start | Incorrect start command |
| Port error | Hardcoded port |
| MongoDB connection failed | Incorrect URI or network access |
| Module not found | Dependency missing from package.json |
| Environment variable undefined | Variable not configured |
| CORS error | Incorrect frontend origin configuration |
| Application crashes | Unhandled error or startup failure |

### Interview Questions

**Q1. What is Render?**

Render is a cloud platform used to deploy and host web applications, APIs, workers, and databases.

**Q2. Why should an application use process.env.PORT?**

Because the deployment platform may assign a dynamic port. The application must listen on the port provided by the environment.

**Q3. What is a build command?**

A command executed during deployment to install dependencies or build the application.

**Q4. What is a start command?**

The command used to launch the application in the deployed environment.

---

# 10. Deploying Node.js on AWS

## What is AWS?

AWS stands for Amazon Web Services.

It is a cloud computing platform that provides infrastructure and managed services for building, deploying, and scaling applications.

Instead of purchasing physical servers, developers can rent computing resources and use managed services.

### Common AWS Services

| AWS Service | Purpose |
|---|---|
| EC2 | Virtual servers |
| S3 | Object storage |
| RDS | Managed relational database |
| Lambda | Serverless computing |
| ECS | Container orchestration |
| ECR | Container image registry |
| CloudFront | Content delivery network |
| Route 53 | DNS management |
| CloudWatch | Monitoring and logs |
| IAM | Identity and access management |
| Secrets Manager | Secure secret storage |
| ElastiCache | Managed caching services |

## 10.1 What is EC2?

EC2 stands for Elastic Compute Cloud.

It provides virtual servers in the cloud.

You can:

- Install Node.js.
- Install Nginx.
- Deploy Express applications.
- Configure a firewall.
- Run PM2.
- Connect a domain.
- Manage application processes.

### EC2 deployment architecture

```text
                 Internet
                    |
                    v
                Domain Name
                    |
                    v
                AWS EC2
                    |
                    v
                  Nginx
                    |
                    v
              Node.js + PM2
                    |
                    v
                Express API
                    |
                    v
                 Database
```

## 10.2 Basic EC2 Deployment Workflow

1. Create an AWS account.
2. Create an EC2 instance.
3. Choose an operating system image.
4. Configure networking and security groups.
5. Connect using SSH.
6. Install Node.js.
7. Clone your GitHub repository.
8. Install dependencies.
9. Configure production environment variables.
10. Start the application.
11. Configure a reverse proxy such as Nginx.
12. Configure HTTPS.
13. Set up monitoring and backups.

### Connect through SSH

```bash
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

The username depends on the selected EC2 operating system image.

### Install Node.js

You can install a supported Node.js release using an appropriate package manager or Node.js version manager.

Verify:

```bash
node -v
npm -v
```

### Clone Project

```bash
git clone YOUR_REPOSITORY_URL

cd your-project

npm ci --omit=dev
```

### Start Application

```bash
npm start
```

For production process management, use PM2 or a suitable process supervisor.

## 10.3 What is Nginx?

Nginx is a web server that can also act as a reverse proxy.

It can receive public HTTP requests and forward them to your Node.js application.

Example:

```text
Client
  |
  v
Nginx :80 / :443
  |
  v
Node.js :3000
```

Example Nginx configuration:

```nginx
server {
    listen 80;

    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Configure HTTPS using an appropriate TLS certificate and redirect HTTP to HTTPS.

## 10.4 What is ECS?

Amazon Elastic Container Service is a managed container orchestration service.

It allows you to deploy and manage Docker containers.

Example:

```text
Docker Image
     |
     v
Amazon ECR
     |
     v
Amazon ECS
     |
     v
Running Containers
     |
     v
Application Users
```

## 10.5 What is AWS Lambda?

AWS Lambda is a serverless compute service.

You provide code, and AWS runs it in response to events.

Examples:

- Process uploaded files.
- Execute scheduled tasks.
- Handle API requests.
- Process queue messages.

You do not manage a traditional always-running server for the function itself.

### EC2 vs ECS vs Lambda

| Feature | EC2 | ECS | Lambda |
|---|---|---|---|
| Main purpose | Virtual server | Container orchestration | Serverless functions |
| Server management | More direct control | Managed orchestration, infrastructure depends on launch type | AWS manages execution infrastructure |
| Docker support | Yes | Native container workflow | Container images supported |
| Best use | Custom server setup | Containerized applications | Event-driven workloads |
| Scaling | Configure/manage | Service-based scaling | Managed function scaling |

### Interview Questions

**Q1. What is AWS?**

AWS is a cloud computing platform offering infrastructure, storage, databases, networking, compute, and managed services.

**Q2. What is EC2?**

EC2 provides virtual computing instances that developers can use as cloud servers.

**Q3. What is S3?**

S3 is an object storage service used for files, images, backups, and other objects.

**Q4. What is Lambda?**

Lambda is a serverless compute service that executes functions in response to events.

**Q5. What is ECS?**

ECS is AWS's container orchestration service used to deploy and manage containers.

**Q6. What is IAM?**

Identity and Access Management controls who or what can access AWS resources and which actions they are allowed to perform.

**Q7. What is CloudWatch?**

CloudWatch is an AWS monitoring and observability service for metrics, logs, and alarms.

---

# 11. Production Environment Variables

## What is a production environment?

Production is the environment where real users access the application.

It differs from local development because it handles real data, real traffic, and real integrations.

### Development vs Production

| Feature | Development | Production |
|---|---|---|
| Purpose | Build and debug | Serve real users |
| Debug logs | Detailed | Controlled |
| Database | Development DB | Production DB |
| Secrets | Local environment | Secure secret configuration |
| Error output | Developer-friendly | Sanitized |
| Monitoring | Basic | Required |
| HTTPS | Optional locally | Essential |
| Debugging | Direct | Controlled and logged |

## 11.1 Example Production Configuration

```env
NODE_ENV=production
PORT=3000

MONGODB_URI=
JWT_SECRET=

REDIS_URL=

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

SMTP_HOST=
SMTP_USER=
SMTP_PASSWORD=
```

These are example variable names. Real values must be supplied securely by the deployment environment.

## 11.2 Why not hardcode secrets?

Bad:

```js
const JWT_SECRET = "my-secret-password";
```

Better:

```js
const JWT_SECRET = process.env.JWT_SECRET;
```

Hardcoded secrets can accidentally be exposed through:

- GitHub repositories.
- Source code.
- Docker images.
- Logs.
- Shared project files.

## 11.3 Production Security Checklist

- Never commit `.env`.
- Use platform environment settings or a secret manager.
- Use different secrets for development and production.
- Rotate exposed secrets.
- Restrict access using least privilege.
- Validate required configuration during startup.
- Avoid printing secrets in logs.
- Use TLS for network communication.
- Keep database credentials restricted.
- Back up important production data.

### Interview Questions

**Q1. What is the difference between development and production environments?**

Development is used to build and debug software, while production is the live environment serving real users.

**Q2. Why should production secrets be stored separately?**

To prevent accidental exposure and allow secure configuration and rotation without changing application source code.

**Q3. What is the principle of least privilege?**

Give each user, application, or service only the permissions required to perform its task.

---

# 12. PM2

## What is PM2?

PM2 is a process manager for Node.js applications.

It helps keep Node.js applications running in production.

If your application crashes, PM2 can automatically restart it.

### Problems without PM2

Suppose you start your application:

```bash
node server.js
```

If the process crashes, the application stops.

If the terminal session closes, the process may also terminate depending on how it was started.

PM2 helps manage this lifecycle.

## 12.1 Install PM2

```bash
npm install -g pm2
```

## 12.2 Start Application

```bash
pm2 start server.js
```

Give the process a name:

```bash
pm2 start server.js --name my-api
```

## 12.3 Important PM2 Commands

```bash
# List processes
pm2 list

# Show process details
pm2 show my-api

# View logs
pm2 logs

# Restart
pm2 restart my-api

# Stop
pm2 stop my-api

# Delete process
pm2 delete my-api

# Monitor processes
pm2 monit
```

## 12.4 PM2 Cluster Mode

Node.js JavaScript execution generally runs on one main event-loop thread per process.

PM2 cluster mode allows multiple application processes to run and share incoming connections through Node.js cluster support.

Example:

```bash
pm2 start server.js -i max
```

`max` asks PM2 to use the available CPU cores according to its cluster configuration.

You can also specify a number:

```bash
pm2 start server.js -i 4
```

### Architecture

```text
             Incoming Requests
                    |
                    v
              PM2 Cluster
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Worker 1  Worker 2  Worker 3
          |         |         |
          v         v         v
       Node.js   Node.js   Node.js
          |         |         |
          +---------+---------+
                    |
                    v
                 Database
```

## 12.5 Startup and Save

Save the current process configuration:

```bash
pm2 save
```

Generate startup instructions:

```bash
pm2 startup
```

Follow the command printed by PM2 to configure startup on the server.

### PM2 vs Nodemon

| Feature | PM2 | Nodemon |
|---|---|---|
| Main purpose | Process management | Development auto-restart |
| Production use | Yes | Generally no |
| Crash restart | Yes | Not designed as a production supervisor |
| Monitoring | Yes | Basic |
| Cluster mode | Yes | No |

### Important PM2 Considerations

- Handle graceful shutdown.
- Close database connections properly.
- Avoid relying only on in-memory session or presence data.
- Use shared storage when multiple processes need common state.
- Monitor memory usage and restarts.
- Configure log rotation.

### Interview Questions

**Q1. What is PM2?**

PM2 is a process manager for Node.js applications that supports process monitoring, automatic restarts, logging, and cluster mode.

**Q2. Why use PM2 in production?**

It helps keep applications running, restarts crashed processes, and provides process management features.

**Q3. What is PM2 cluster mode?**

It runs multiple instances of an application to use multiple CPU cores and handle more requests.

**Q4. What is the difference between PM2 and Nodemon?**

PM2 is designed for process management and production operations, while Nodemon is primarily a development tool that restarts the application when files change.

---

# 13. CI/CD

## What is CI/CD?

CI/CD stands for Continuous Integration and Continuous Delivery or Continuous Deployment.

It is a software development practice that automates testing, building, and releasing applications.

### Problem without CI/CD

Imagine a developer makes changes to a backend.

They must manually:

1. Run tests.
2. Check code.
3. Build the application.
4. Deploy the application.
5. Verify that deployment works.

Doing this repeatedly is time-consuming and error-prone.

CI/CD automates much of this workflow.

## 13.1 Continuous Integration (CI)

Continuous Integration means frequently integrating code changes into a shared repository and automatically checking them.

Typical CI steps:

- Developer pushes code.
- Automated tests run.
- Code quality checks execute.
- Build verification happens.
- Failures are reported.

## 13.2 Continuous Delivery

Continuous Delivery means the application is automatically built and prepared for release.

A deployment to production may still require manual approval.

## 13.3 Continuous Deployment

Continuous Deployment automatically releases changes to production after all required checks pass.

### CI/CD Workflow

```text
Developer Writes Code
         |
         v
     Git Commit
         |
         v
     Git Push
         |
         v
   GitHub Repository
         |
         v
     CI Pipeline
         |
    +----+----+
    |         |
    v         v
  Tests    Linting
    |         |
    +----+----+
         |
         v
   Build Successful?
         |
         v
    Deployment
         |
         v
    Production
         |
         v
    Monitoring
```

## 13.4 GitHub Actions

GitHub Actions is a CI/CD automation platform integrated with GitHub.

You can create workflows using YAML files.

### Create workflow directory

```text
.github/
  workflows/
    ci.yml
```

### Example CI workflow

Create `.github/workflows/ci.yml`:

```yaml
name: Node.js CI

on:
  push:
    branches: [main]

  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

This example assumes your project has a working `npm test` script.

## 13.5 Add Linting and Build

```yaml
      - name: Run lint
        run: npm run lint --if-present

      - name: Build application
        run: npm run build --if-present
```

`--if-present` prevents npm from failing when a script is not defined.

## 13.6 Continuous Deployment

A deployment workflow may:

1. Build a Docker image.
2. Push it to a container registry.
3. Deploy the image to a cloud service.
4. Run health checks.
5. Report deployment status.

Deployment can also be handled by a platform such as Render when it automatically deploys after changes are pushed to a connected Git branch.

### CI vs CD

| CI | CD |
|---|---|
| Integrates code changes | Delivers or deploys releases |
| Runs tests and checks | Automates release workflows |
| Detects problems early | Speeds up software delivery |
| Happens frequently | Follows successful validation |

### Interview Questions

**Q1. What is CI/CD?**

CI/CD is a software engineering practice that automates code integration, testing, building, and application delivery or deployment.

**Q2. What is Continuous Integration?**

It is the practice of frequently integrating code changes and automatically running checks to identify problems early.

**Q3. Difference between Continuous Delivery and Continuous Deployment?**

Continuous Delivery keeps software ready for release, often with a manual production approval. Continuous Deployment automatically releases every change that passes the pipeline.

**Q4. What is GitHub Actions?**

It is GitHub's automation platform used to execute workflows for testing, building, and deploying applications.

**Q5. Why use CI/CD?**

It reduces manual work, catches errors earlier, improves release consistency, and speeds up software delivery.

---

# 14. Monitoring and Debugging

## What is Monitoring?

Monitoring means continuously observing an application's health, performance, and behavior.

A production application should not only run; developers should also know when it fails or becomes slow.

### Important monitoring metrics

| Metric | Purpose |
|---|---|
| CPU usage | Measures processor consumption |
| Memory usage | Measures RAM consumption |
| Response time | Measures request processing time |
| Error rate | Measures failed requests |
| Request count | Measures incoming traffic |
| Database latency | Measures database performance |
| Uptime | Measures service availability |
| Queue length | Measures pending background jobs |

## 14.1 Node.js process monitoring

Node.js provides built-in process information.

```js
console.log(process.memoryUsage());
```

Example output:

```js
{
  rss: 50000000,
  heapTotal: 10000000,
  heapUsed: 8000000,
  external: 2000000,
  arrayBuffers: 1000000
}
```

Important fields:

- `rss`: Total resident memory used by the process.
- `heapTotal`: V8 heap memory allocated.
- `heapUsed`: V8 heap currently used.
- `external`: Memory associated with native objects and external allocations.
- `arrayBuffers`: Memory used by ArrayBuffers and related buffers.

## 14.2 Performance monitoring

Use `perf_hooks` to measure execution time.

```js
const { performance } = require("node:perf_hooks");

const start = performance.now();

// Some operation
for (let i = 0; i < 1000000; i++) {}

const end = performance.now();

console.log(`Execution time: ${end - start} ms`);
```

## 14.3 Debugging with Node.js Inspector

Start the application with:

```bash
node --inspect server.js
```

Or:

```bash
node --inspect-brk server.js
```

`--inspect-brk` pauses execution at the beginning until a debugger connects.

You can use Chrome DevTools or VS Code to:

- Set breakpoints.
- Inspect variables.
- View the call stack.
- Step through code.
- Investigate performance issues.

Do not expose the inspector port publicly in production.

## 14.4 Application Logging

Example:

```js
logger.info({
  event: "user_login",
  userId: "123",
});
```

Error logging:

```js
logger.error({
  event: "database_error",
  message: error.message,
});
```

Do not log secrets, authentication tokens, passwords, or unnecessary personal information.

## 14.5 Health Check Endpoint

A health check lets deployment platforms and monitoring systems check whether an application is responding.

```js
app.get("/health", (req, res) => {
  res.status(200).json({
    status: "healthy",
    timestamp: new Date().toISOString(),
  });
});
```

A more complete application can expose separate checks for:

- Liveness: Is the process running?
- Readiness: Is the application ready to serve requests?
- Dependencies: Are required services available?

Do not report readiness as healthy if a critical dependency is unavailable.

## 14.6 Monitoring Tools

| Tool | Purpose |
|---|---|
| PM2 Monitoring | Process monitoring |
| AWS CloudWatch | AWS logs and metrics |
| Sentry | Error tracking |
| Datadog | Application monitoring |
| New Relic | Application performance monitoring |
| Prometheus | Metrics collection |
| Grafana | Metrics visualization |

### Interview Questions

**Q1. What is application monitoring?**

It is the continuous observation of application health, availability, performance, and errors.

**Q2. What is debugging?**

Debugging is the process of identifying, analyzing, and fixing software defects.

**Q3. What is a health check endpoint?**

An API endpoint used by monitoring systems or deployment platforms to determine whether an application is healthy or ready.

**Q4. What is heap memory?**

Heap memory is a region used by the JavaScript engine to store dynamically allocated objects and other JavaScript data.

**Q5. What is the difference between monitoring and logging?**

Monitoring tracks metrics and system health, while logging records events and detailed application activity. They complement each other.

---

# 15. Testing in Node.js

## What is Software Testing?

Software testing is the process of verifying that an application behaves as expected.

Testing helps identify bugs before code reaches production.

### Why is testing important?

- Prevents regressions.
- Improves code quality.
- Detects bugs early.
- Makes refactoring safer.
- Documents expected behavior.
- Increases confidence during deployment.

## 15.1 Types of Testing

| Testing Type | Purpose |
|---|---|
| Unit Testing | Test individual functions or units |
| Integration Testing | Test interactions between components |
| API Testing | Test HTTP endpoints |
| End-to-End Testing | Test complete user workflows |
| Performance Testing | Evaluate speed and capacity |
| Security Testing | Identify security weaknesses |

### Testing Pyramid

```text
             /\
            /  \
           / E2E\
          /------\
         /Integr. \
        /----------\
       / Unit Tests \
      /--------------\
```

Unit tests are generally numerous and fast. Integration and end-to-end tests cover larger parts of the application.

---

## 15.2 Node.js Built-in Test Runner

Node.js includes a built-in test runner through the `node:test` module.

You do not need to install an external testing library to use it.

Create `math.js`:

```js
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

module.exports = {
  add,
  subtract,
};
```

Create `math.test.js`:

```js
const test = require("node:test");
const assert = require("node:assert");

const { add, subtract } = require("./math");

test("addition should return correct result", () => {
  assert.strictEqual(add(2, 3), 5);
});

test("subtraction should return correct result", () => {
  assert.strictEqual(subtract(5, 2), 3);
});
```

Run:

```bash
node --test
```

### Important assertion methods

```js
assert.strictEqual(2 + 3, 5);

assert.deepStrictEqual(
  { name: "Monty" },
  { name: "Monty" }
);

assert.ok(true);

assert.throws(() => {
  throw new Error("Something went wrong");
});
```

The Node.js test runner also supports asynchronous tests, test hooks, subtests, and test filtering.

---

# 16. Jest Testing Framework

## What is Jest?

Jest is a JavaScript testing framework used for unit, integration, and other automated tests.

It provides:

- Test execution.
- Assertions.
- Mock functions.
- Setup and teardown hooks.
- Code coverage.
- Snapshot testing.

## 16.1 Install Jest

```bash
npm install -D jest
```

Configure `package.json`:

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  }
}
```

## 16.2 Create a function

`math.js`:

```js
function add(a, b) {
  return a + b;
}

module.exports = add;
```

## 16.3 Create a test

`math.test.js`:

```js
const add = require("./math");

test("adds two numbers", () => {
  expect(add(2, 3)).toBe(5);
});

test("adds negative numbers", () => {
  expect(add(-2, -3)).toBe(-5);
});
```

Run:

```bash
npm test
```

## 16.4 Common Jest Matchers

| Matcher | Purpose |
|---|---|
| `toBe()` | Strict equality |
| `toEqual()` | Deep equality |
| `toBeTruthy()` | Truthy value |
| `toBeFalsy()` | Falsy value |
| `toContain()` | Check array/string contains value |
| `toHaveLength()` | Check length |
| `toThrow()` | Check thrown error |
| `toHaveBeenCalled()` | Check mock function invocation |

## 16.5 Mock Functions

Mock functions let you replace dependencies during testing.

```js
test("mock function example", () => {
  const callback = jest.fn();

  callback("Hello");

  expect(callback).toHaveBeenCalled();

  expect(callback).toHaveBeenCalledWith("Hello");
});
```

### Node Test Runner vs Jest

| Feature | Node Test Runner | Jest |
|---|---|---|
| Installation | Built into Node.js | External package |
| Assertions | `node:assert` | Jest matchers |
| Mocking | Available through test utilities | Built-in mock functions |
| Coverage | Supported through Node tooling | Built-in coverage options |
| Setup | Lightweight | More features |
| Best use | Native Node testing | Feature-rich JS testing |

### Interview Questions

**Q1. What is unit testing?**

Testing a small, isolated part of an application, such as a function or module.

**Q2. What is Jest?**

Jest is a JavaScript testing framework that provides test execution, assertions, mocks, and coverage tools.

**Q3. What is the Node.js Test Runner?**

It is Node.js's built-in testing facility available through the `node:test` module.

**Q4. What is mocking?**

Mocking replaces a real dependency with a controlled fake implementation so tests can verify behavior without relying on external systems.

---

# 17. Integration Testing

## What is Integration Testing?

Integration testing verifies that multiple application components work correctly together.

For example, a registration API may involve:

- Express routes.
- Validation middleware.
- Authentication logic.
- User controller.
- Mongoose model.
- MongoDB database.

Unit testing might test the controller's individual functions. Integration testing verifies that the complete request flow works with its dependencies.

### Architecture

```text
HTTP Request
     |
     v
Express Route
     |
     v
Validation Middleware
     |
     v
Controller
     |
     v
Service
     |
     v
MongoDB
     |
     v
HTTP Response
```

## 17.1 Supertest

Supertest is a library used to test HTTP endpoints.

Install:

```bash
npm install -D supertest
```

### Create an Express application

`app.js`:

```js
const express = require("express");

const app = express();

app.use(express.json());

app.get("/api/health", (req, res) => {
  res.status(200).json({
    success: true,
    message: "API is working",
  });
});

module.exports = app;
```

Keep application creation separate from `server.listen()` so tests can import the app without starting a separate network listener.

### Create a test

`app.test.js`:

```js
const request = require("supertest");

const app = require("./app");

describe("Health API", () => {
  test("should return API health", async () => {
    const response = await request(app)
      .get("/api/health");

    expect(response.status).toBe(200);

    expect(response.body).toEqual({
      success: true,
      message: "API is working",
    });
  });
});
```

Run:

```bash
npm test
```

This example uses Jest with Supertest.

## 17.2 Database Integration Testing

For database-dependent APIs:

1. Create a dedicated test database.
2. Connect before tests.
3. Seed required test data.
4. Execute API requests.
5. Assert response and database state.
6. Clean up test data.
7. Close database connections.

Example lifecycle using Jest:

```js
beforeAll(async () => {
  // Connect to test database.
});

afterAll(async () => {
  // Close database connection.
});

beforeEach(async () => {
  // Reset or prepare test data.
});
```

Use an isolated test database. Never run destructive test cleanup against production data.

### Unit vs Integration Testing

| Unit Testing | Integration Testing |
|---|---|
| Tests individual units | Tests multiple components together |
| Usually faster | Usually slower |
| Often mocks dependencies | Often uses real or test dependencies |
| Finds local logic errors | Finds interaction errors |
| Example: Test password validation | Example: Test registration API with database |

### Interview Questions

**Q1. What is integration testing?**

It verifies that multiple components or services interact correctly.

**Q2. What is Supertest?**

Supertest is a library used to send HTTP requests to an application and assert the returned responses.

**Q3. Why separate app.js and server.js?**

It allows tests to import the Express application without automatically starting the production HTTP server.

**Q4. Should integration tests use the production database?**

No. Use an isolated test database or dedicated test environment.

---

# 18. API Testing with Postman

## What is Postman?

Postman is an API development and testing platform used to send HTTP requests and inspect responses.

It helps developers test APIs without building a frontend.

### What can Postman do?

- Send GET, POST, PUT, PATCH, and DELETE requests.
- Add request headers.
- Send JSON request bodies.
- Test authentication.
- Store environment variables.
- Organize API collections.
- Write automated test scripts.
- Run collections.
- Generate API documentation.

## 18.1 Send a GET Request

Example:

```text
GET http://localhost:3000/api/v1/users
```

Postman steps:

1. Open Postman.
2. Create a new HTTP request.
3. Select GET.
4. Enter the URL.
5. Click Send.
6. Inspect the response.

## 18.2 Send a POST Request

Example:

```text
POST http://localhost:3000/api/v1/users
```

Select:

```text
Body → raw → JSON
```

Request body:

```json
{
  "name": "Monty",
  "email": "monty@example.com",
  "password": "StrongPassword123"
}
```

Click Send.

## 18.3 Add Headers

Example:

```text
Content-Type: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Headers provide additional information about the request.

## 18.4 Test Authentication

For protected routes:

```text
GET /api/v1/profile
```

Header:

```text
Authorization: Bearer YOUR_ACCESS_TOKEN
```

The backend verifies the token and checks whether the user has permission to access the resource.

## 18.5 Postman Environments

Environments allow you to store reusable variables.

Example:

```text
baseUrl = http://localhost:3000
token = YOUR_ACCESS_TOKEN
```

Use:

```text
{{baseUrl}}/api/v1/users
```

For authentication:

```text
Bearer {{token}}
```

Create separate environments for:

- Local development.
- Testing.
- Staging.
- Production.

Be careful not to export or share real production secrets.

## 18.6 Postman Tests

Postman supports JavaScript-based test scripts.

Example:

```js
pm.test("Status code should be 200", function () {
  pm.response.to.have.status(200);
});
```

Check response body:

```js
pm.test("Response should contain success", function () {
  const response = pm.response.json();

  pm.expect(response.success).to.eql(true);
});
```

Check response time:

```js
pm.test("Response time should be below 1000ms", function () {
  pm.expect(pm.response.responseTime).to.be.below(1000);
});
```

## 18.7 Postman Collections

A collection is a group of related API requests.

Example:

```text
Node.js Backend API
│
├── Authentication
│   ├── Register
│   ├── Login
│   └── Get Profile
│
├── Users
│   ├── Get All Users
│   ├── Get User
│   └── Update User
│
└── Products
    ├── Create Product
    ├── Get Products
    └── Delete Product
```

Collections make API testing organized and repeatable.

### Interview Questions

**Q1. What is Postman?**

Postman is a platform used to develop, test, document, and collaborate on APIs.

**Q2. What is a Postman collection?**

A collection is a group of saved API requests organized around a particular API or workflow.

**Q3. What is a Postman environment?**

An environment stores reusable variables such as base URLs and access tokens.

**Q4. Can Postman automate API testing?**

Yes. Postman supports JavaScript test scripts, collection runs, and automated execution through supported CLI and CI workflows.

**Q5. What is the difference between API testing and integration testing?**

API testing focuses on verifying API behavior and responses. Integration testing focuses on whether multiple internal or external components work correctly together. They can overlap.

---

# 19. Complete Production Deployment Workflow

Now combine the concepts into a practical deployment workflow.

Suppose you have created an Express backend using:

- Node.js.
- Express.
- MongoDB.
- Redis.
- JWT authentication.
- Socket.IO.
- Cloudinary.

### Complete workflow

```text
          Local Development
                 |
                 v
          Write Application
                 |
                 v
           npm Scripts
                 |
                 v
         Unit + API Testing
                 |
                 v
             Git Commit
                 |
                 v
          GitHub Repository
                 |
                 v
            CI Pipeline
                 |
          +------+------+
          |             |
          v             v
        Tests        Linting
          |             |
          +------+------+
                 |
                 v
          Build Application
                 |
                 v
          Docker Image (optional)
                 |
                 v
          Cloud Deployment
           /           \
          v             v
       Render          AWS
          |             |
          +------+------+
                 |
                 v
       Production Environment
                 |
                 v
       Environment Configuration
                 |
                 v
          Start Node.js App
                 |
                 v
       PM2 / Platform Runtime
                 |
                 v
        Monitoring + Logging
                 |
                 v
        Bug Fixes and Updates
                 |
                 v
           New CI/CD Cycle
```

## Production Deployment Checklist

### Code and Dependencies

- [ ] `package.json` configured correctly.
- [ ] `package-lock.json` committed.
- [ ] Dependencies reviewed.
- [ ] Production start script configured.
- [ ] `.gitignore` configured.
- [ ] No secrets in source code.

### Testing

- [ ] Unit tests pass.
- [ ] Integration tests pass.
- [ ] API endpoints tested.
- [ ] Authentication tested.
- [ ] Error handling tested.

### Deployment

- [ ] Application listens on environment port.
- [ ] Environment variables configured.
- [ ] Database connection verified.
- [ ] HTTPS enabled.
- [ ] CORS configured correctly.
- [ ] Health check configured.
- [ ] Production logs accessible.

### Security

- [ ] Production secrets protected.
- [ ] Dependencies updated.
- [ ] Rate limiting enabled.
- [ ] Secure HTTP headers configured.
- [ ] Authentication and authorization tested.
- [ ] Database access restricted.
- [ ] Backups configured.

### Monitoring

- [ ] Error monitoring configured.
- [ ] CPU and memory monitored.
- [ ] Response time monitored.
- [ ] Database health monitored.
- [ ] Alerts configured.
- [ ] Restart and recovery behavior tested.

---

# 20. Practical Projects

## Beginner Projects

### Project 1: Deploy a Basic Node.js API

Features:

- Express backend.
- npm scripts.
- Environment variables.
- GitHub repository.
- Render deployment.
- Production URL.
- Postman testing.

### Project 2: Dockerize a Node.js API

Features:

- Dockerfile.
- Docker image.
- Container.
- Port mapping.
- Environment variables.
- Docker Compose.
- MongoDB container.

### Project 3: Automated Testing Setup

Features:

- Node.js Test Runner or Jest.
- Unit testing.
- API testing.
- Supertest.
- Test database.
- Code coverage.

## Intermediate Projects

### Project 4: Production-ready Backend Deployment

Features:

- Express.
- MongoDB Atlas.
- Redis.
- JWT authentication.
- Pino logging.
- Centralized error handling.
- Render deployment.
- Environment configuration.
- Monitoring.

### Project 5: Dockerized Full-stack Backend

Features:

- Node.js API.
- MongoDB.
- Redis.
- Docker Compose.
- Persistent volumes.
- Container networking.
- Health checks.

### Project 6: CI/CD Pipeline

Features:

- GitHub Actions.
- Automated tests.
- Linting.
- Build validation.
- Docker image build.
- Automated deployment.
- Deployment verification.

## Advanced Project

### Project 7: Production Deployment of an Event Booking Platform

Deploy an event booking backend with:

- Authentication.
- Role-based access.
- Event management.
- Ticket booking.
- Payment gateway.
- Webhook handling.
- QR ticket generation.
- Real-time entry verification.
- Email notifications.
- Background workers.
- Redis caching.
- Docker.
- CI/CD.
- Production monitoring.

Recommended stack:

```text
Runtime: Node.js
Framework: Express
Database: MongoDB
Cache: Redis
Real-time: Socket.IO
Authentication: JWT
Validation: Zod
Logging: Pino
Testing: Jest + Supertest
API Testing: Postman
Containerization: Docker
Deployment: Render / AWS
Process Management: PM2 (where applicable)
CI/CD: GitHub Actions
```

---

# 21. Interview Questions and Answers

**Q1. What is DevOps?**

DevOps is a set of practices and cultural approaches that improve collaboration between software development and operations teams through automation, continuous delivery, monitoring, and reliable infrastructure management.

**Q2. What is npm?**

npm is the package manager commonly used with Node.js to install, manage, and publish JavaScript packages and run project scripts.

**Q3. What is package.json?**

It is the Node.js project manifest containing metadata, scripts, and dependency declarations.

**Q4. What is package-lock.json?**

It records the exact dependency tree resolved by npm to support reproducible installations.

**Q5. What is npm ci?**

It performs a clean installation using the lockfile and is commonly used in CI pipelines.

**Q6. What is Semantic Versioning?**

A versioning system using MAJOR.MINOR.PATCH to represent breaking changes, new compatible features, and bug fixes.

**Q7. What are environment variables?**

They are configuration values provided to a running process through its environment.

**Q8. What is dotenv?**

A library that loads variables from a `.env` file into Node.js `process.env`.

**Q9. What is Docker?**

A platform used to package and run applications inside isolated containers.

**Q10. What is the difference between Docker image and container?**

An image is a packaged template, while a container is a running instance of that image.

**Q11. What is Docker Compose?**

A tool for defining and managing applications containing multiple Docker services.

**Q12. What is a Docker volume?**

A mechanism for persistent data storage outside a container's writable filesystem.

**Q13. What is Render?**

Render is a cloud platform used to deploy and host web services, APIs, workers, and other application components.

**Q14. What is AWS?**

AWS is a cloud platform that provides compute, storage, networking, databases, and other managed services.

**Q15. What is EC2?**

EC2 provides virtual servers in the AWS cloud.

**Q16. What is S3?**

S3 is an object storage service used for storing files and other data.

**Q17. What is Lambda?**

Lambda is a serverless compute service that executes code in response to events.

**Q18. What is PM2?**

PM2 is a Node.js process manager used for restarting, monitoring, and managing application processes.

**Q19. What is cluster mode?**

Cluster mode runs multiple Node.js worker processes to use multiple CPU cores.

**Q20. What is CI/CD?**

CI/CD automates code integration, testing, building, and application delivery or deployment.

**Q21. What is GitHub Actions?**

GitHub Actions is an automation platform used to create CI/CD workflows directly in GitHub repositories.

**Q22. What is application monitoring?**

Monitoring tracks application performance, availability, errors, and resource consumption.

**Q23. What is unit testing?**

Unit testing verifies individual functions or components independently.

**Q24. What is integration testing?**

Integration testing verifies that multiple components work together correctly.

**Q25. What is Jest?**

Jest is a JavaScript testing framework that supports assertions, mocking, test execution, and coverage.

**Q26. What is Supertest?**

Supertest is a library used to test HTTP endpoints by making requests to an application.

**Q27. What is Postman?**

Postman is a tool used to send API requests, test responses, manage collections, and automate API testing.

**Q28. Why should tests run before deployment?**

Tests help catch defects before changes reach production, reducing the risk of broken releases.

**Q29. What is a health check?**

A health check is a mechanism that reports whether an application or service is healthy or ready to serve requests.

**Q30. What is a reverse proxy?**

A reverse proxy receives requests from clients and forwards them to backend servers. Nginx is a common example.

**Q31. What is the difference between a container and a virtual machine?**

Containers share the host operating system kernel, while virtual machines run separate guest operating systems on virtualized hardware.

**Q32. Why is Docker useful in CI/CD?**

Docker packages applications into consistent images that can be built, tested, stored, and deployed across environments.

**Q33. What is graceful shutdown?**

Graceful shutdown is the process of stopping an application safely by finishing or rejecting in-flight work, closing connections, and releasing resources.

**Q34. What is a staging environment?**

A staging environment is a pre-production environment used to validate application changes before releasing them to production.

**Q35. What is the difference between horizontal and vertical scaling?**

Vertical scaling increases the resources of one machine. Horizontal scaling adds more machines or application instances.

---

# 22. Quick Revision Cheat Sheet

| Concept | Meaning |
|---|---|
| npm | Node.js package manager |
| npm scripts | Custom project commands |
| package.json | Project manifest |
| package-lock.json | Exact dependency lockfile |
| node_modules | Installed dependencies |
| dependencies | Runtime packages |
| devDependencies | Development packages |
| SemVer | MAJOR.MINOR.PATCH |
| process.env | Environment configuration |
| dotenv | Loads `.env` variables |
| Dockerfile | Image build instructions |
| Docker image | Application package template |
| Container | Running image instance |
| Docker Compose | Multi-container management |
| Render | Cloud application deployment |
| AWS | Cloud computing platform |
| EC2 | Virtual server |
| S3 | Object storage |
| Lambda | Serverless compute |
| ECS | Container orchestration |
| PM2 | Node.js process manager |
| CI | Continuous Integration |
| CD | Continuous Delivery/Deployment |
| Jest | JavaScript testing framework |
| Node Test Runner | Built-in Node.js testing |
| Supertest | HTTP integration testing |
| Postman | API testing platform |
| CloudWatch | AWS monitoring |
| Nginx | Web server and reverse proxy |

## Important Commands

```bash
# Project initialization
npm init -y

# Install dependencies
npm install

# Clean dependency installation
npm ci

# Start application
npm start

# Development
npm run dev

# Run tests
npm test

# Check outdated packages
npm outdated

# Check security advisories
npm audit

# Docker
docker build -t my-node-app .
docker run -p 3000:3000 my-node-app
docker ps
docker logs CONTAINER_ID

# Docker Compose
docker compose up --build
docker compose down

# PM2
pm2 start server.js
pm2 list
pm2 logs
pm2 restart my-api
pm2 save

# Git
git add .
git commit -m "Update backend"
git push origin main
```

---

# 23. Module Completion Checklist

You should be able to:

### npm and Package Management

- [ ] Understand npm scripts.
- [ ] Explain package.json.
- [ ] Explain package-lock.json.
- [ ] Understand dependencies and devDependencies.
- [ ] Understand peerDependencies and optionalDependencies.
- [ ] Explain semantic versioning.
- [ ] Use npm install and npm ci correctly.

### Environment Configuration

- [ ] Understand development, testing, staging, and production.
- [ ] Use process.env.
- [ ] Configure dotenv.
- [ ] Validate required environment variables.
- [ ] Protect production secrets.

### Docker

- [ ] Explain Docker fundamentals.
- [ ] Understand images and containers.
- [ ] Create a Dockerfile.
- [ ] Dockerize a Node.js application.
- [ ] Use Docker volumes.
- [ ] Understand Docker networking.
- [ ] Use Docker Compose.
- [ ] Understand container security.

### Deployment

- [ ] Deploy a Node.js API on Render.
- [ ] Configure production environment variables.
- [ ] Understand AWS services.
- [ ] Understand EC2 deployment.
- [ ] Understand S3, Lambda, and ECS.
- [ ] Understand Nginx and reverse proxies.
- [ ] Configure HTTPS.

### Production Management

- [ ] Understand PM2.
- [ ] Run applications in cluster mode.
- [ ] Configure process restarts.
- [ ] Understand graceful shutdown.
- [ ] Monitor application health.

### CI/CD and Testing

- [ ] Explain CI/CD.
- [ ] Create a GitHub Actions workflow.
- [ ] Automate tests.
- [ ] Understand unit testing.
- [ ] Use Node.js Test Runner or Jest.
- [ ] Write integration tests using Supertest.
- [ ] Test APIs using Postman.
- [ ] Understand monitoring and debugging.

---

# Final Goal

**Module 14 is complete when you can take a Node.js backend from your local machine, test it, package it with Docker, deploy it to a cloud platform, configure production secrets, automate deployment checks, and monitor the running application.**

## Recommended Practical Learning Order

1. npm scripts and package management.
2. Environment variables and production configuration.
3. Node.js testing with Jest or the built-in test runner.
4. API testing using Postman.
5. Docker fundamentals.
6. Dockerizing a Node.js application.
7. Deploying on Render.
8. PM2 and production process management.
9. AWS fundamentals and EC2 deployment.
10. GitHub Actions and CI/CD.
11. Monitoring, logging, and debugging.
12. Complete production deployment project.

**Final advice:** Do not just memorize Docker, AWS, or CI/CD definitions. Deploy one of your existing Express/MongoDB projects, automate its tests, and document the entire deployment process. That practical experience is much more valuable in interviews than knowing commands without understanding why they are used.