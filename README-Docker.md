# Docker Setup Guide

This project is containerized using Docker and Docker Compose. It consists of:
- **Frontend**: Quasar Framework (SPA) served by Nginx.
- **Backend**: Node.js Express API.

## Prerequisites
- [Docker](https://www.docker.com/products/docker-desktop) installed.
- [Docker Compose](https://docs.docker.com/compose/install/) installed (usually included with Docker Desktop).

## How to Build and Run

1.  **Build and Start Services**
    Run the following command in the root directory:
    ```bash
    docker-compose up --build
    ```
    This command will:
    - Build the frontend and backend images.
    - Create the necessary network and volumes.
    - Start the services.

2.  **Access the Application**
    - **Frontend**: Open [http://localhost:8080](http://localhost:8080) in your browser.
    - **Backend API**: Accessible at [http://localhost:3000](http://localhost:3000) (or via frontend proxy at `/api`).

## Configuration Details

### Frontend
- The frontend is built as a Static SPA.
- **Nginx** is used to serve the static files and act as a **Reverse Proxy**.
- Requests to `/api/*` are forwarded to the `backend` service automatically.
- No need to configure `API_URL` manually for production; it defaults to `/api`.

### Backend
- Runs on port 3000.
- Connects to the same `app-network` as the frontend.

## Troubleshooting

- **Logs**: To see logs, keep the terminal open where you ran `docker-compose up`, or run:
  ```bash
  docker-compose logs -f
  ```
- **Rebuild**: If you make changes to `package.json` or Dockerfiles, force a rebuild:
  ```bash
  docker-compose up --build --force-recreate
  ```
