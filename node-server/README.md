# Node.js Express Server

A professional, lightweight Node.js server built with Express.

## Features

- **Express Framework**: Fast, unopinionated, minimalist web framework.
- **Middleware**:
  - `cors`: Cross-Origin Resource Sharing support.
  - `morgan`: HTTP request logger.
  - `dotenv`: Environment variable management.
  - `express.json()`: Built-in JSON body parsing.
- **Health Check**: Dedicated endpoint for monitoring server status.
- **Error Handling**: Centralized error handling middleware.

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm

### Installation

1. Install dependencies:
   ```bash
   npm install
   ```

2. Create a `.env` file (optional, defaults to port 3000):
   ```env
   PORT=3000
   ```

### Running the Server

- Start the server:
  ```bash
   node index.js
   ```

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| GET | `/` | Welcome message and server status |
| GET | `/api/health` | Server health and uptime information |
| GET | `/api/hello` | Greeting endpoint (supports `?name=...` query param) |

## Project Structure

```text
node-server/
├── index.js        # Main entry point
├── .env            # Environment configuration
├── package.json    # Project dependencies and scripts
└── README.md       # Documentation
```

## Deployment (Permanent Hosting)

To host this server permanently, you can use **Render** (recommended for beginners):

1. **Push to GitHub**: Create a new repository on GitHub and push your code there.
2. **Connect to Render**:
   - Log in to [Render](https://render.com/).
   - Click **New +** and select **Web Service**.
   - Connect your GitHub repository.
3. **Configure Settings**:
   - **Runtime**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
4. **Environment Variables**:
   - Add any variables from your `.env` file in the "Environment" tab on Render.

Your server will be live at a permanent `onrender.com` URL!
