Node.js + Docker Sample Project

This is a simple Node.js application that runs inside a Docker container using an Express.js server.

1. Project Structure
.
├── server.js
├── package.json
├── package-lock.json
├── Dockerfile
└── README.md

2. Features

Simple Express.js server

Runs fully inside Docker

Uses lightweight Node.js 18 Alpine image

Exposes port 3000

Installs only production dependencies

3. Requirements

Docker installed

Node.js installed (optional for running locally)

4. Run Locally (Without Docker)
npm install
node server.js


Open in browser:

http://localhost:3000

5. Run With Docker
Step 1 — Build the Docker Image
docker build -t node-docker-sample .

Step 2 — Run the Docker Container
docker run -p 3000:3000 node-docker-sample


Then visit:

http://localhost:3000


You should see:

Hello from Docker + Node.js!

6. Dockerfile (for reference)
FROM node:18-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]

7. Example server.js (for reference)
const express = require("express");
const app = express();
const PORT = process.env.PORT || 3000;

app.get("/", (req, res) => {
    res.send("Hello from Docker + Node.js!");
});

app.listen(PORT, () => {
    console.log(`Server running on http://localhost:${PORT}`);
});

8. Docker Cleanup (Optional)

List all containers:

docker ps -a


Stop a container:

docker stop <container_id>


Remove a container:

docker rm <container_id>


Remove an image:

docker rmi node-docker-sample

9. Notes

This is a minimal setup ideal for learning how to run Node.js applications inside Docker. You can extend it with additional routes, environment variables, or multi-stage Docker builds later.
