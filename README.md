# Collaborative Code Editor: Docker + AWS sample

Real-time collaborative code editor packaged as a single Docker image, with notes on deploying it to AWS. Several users join by name and edit the same document live.

## Features
- Monaco editor (the VS Code editor) in the browser
- Real-time shared editing with Yjs (CRDT) over Socket.IO
- Join by username (kept in the URL), list of connected users
- `GET /health` endpoint
- Multi-stage Dockerfile: builds the frontend, then serves it from the backend

## Tech stack
- **Frontend:** React, Vite, `@monaco-editor/react`, Yjs, y-monaco, y-socket.io
- **Backend:** Node.js, Express 5, Socket.IO, y-socket.io
- **Deploy:** Docker (node:20-alpine), AWS (see `aws-setup.pdf`)

## Project structure
```
docker-aws-main/
  Frontend/      React + Vite app (src/app/App.jsx)
  Backend/       Express + Socket.IO server (server.js)
  dockerfile     Multi-stage build
  docker.pdf     Docker notes
  aws-setup.pdf  AWS setup notes
```

## How to run
**Docker**
```bash
cd docker-aws-main
docker build -t collab-editor -f dockerfile .
docker run -p 3000:3000 collab-editor
```
Open http://localhost:3000.

**Local development**
```bash
cd docker-aws-main/Backend && npm install && npm run dev
cd docker-aws-main/Frontend && npm install && npm run dev
```
