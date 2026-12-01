# DevOps Lab 2 - Docker Containerization

A simple Node.js web application containerized using Docker.

## Project Files
- **`Dockerfile`**: Defines the Node.js environment, installs dependencies, and starts the server.
- **`index.js`**: Express web server running on port `3000`.
- **`package.json`**: Lists project metadata and dependencies.

## How to Build and Run with Docker

1. **Build the Docker image:**
   ```bash
   docker build -t devops-lab2 .
   ```

2. **Run the Docker container:**
   ```bash
   docker run -p 3000:3000 devops-lab2
   ```

3. **Open in browser:**
   Visit `http://localhost:3000` to view the running application.
