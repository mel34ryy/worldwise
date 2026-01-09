# WorldWise

Short instructions to run the project and the JSON server used for local API.

## Prerequisites

- Node.js (v14+ recommended)
- npm or yarn

## 🗄️ JSON Server Setup (Local Backend)

This project uses **JSON Server** as a mock backend to store visited cities and related data.

### Prerequisites

Make sure you have **Node.js** installed on your machine.

### Install JSON Server

If you don’t have JSON Server installed globally, run:

```bash
npm install -g json-server
```

Or install it locally in the project:

```bash
npm install json-server
```

### Start the JSON Server

From the project root directory, run:

```bash
npm run server
```

> The server will run at:
> **[http://localhost:8000](http://localhost:8000)**

### Available Endpoints

- `GET /cities` – fetch all saved cities
- `POST /cities` – add a new city
- `DELETE /cities/:id` – remove a city

### Notes

- Make sure the JSON server is running **before starting the React app**.
- The React app fetches data from `http://localhost:8000/cities`.

---

### (Optional) Add This to Your Scripts Section

If you want to be extra professional, you can also add this to `package.json`:

```json
"scripts": {
  "server": "json-server --watch data/cities.json --port 8000"
}
```

Then run:

```bash
npm run server
```

## Run (local)

1. Install dependencies:

```bash
npm install
```

2. Start the local JSON Server (uses the script in package.json):

```bash
npm run server
```

This runs json-server watching data/cities.json on port 8000 (with the configured delay).

3. Start the development server:

```bash
npm run dev
```

Open the app at http://localhost:3000 (or the port shown by Vite).

## Troubleshooting

- If port 8000 is in use, change `--port` to a free port and update your app's API base URL accordingly.
- Use `npx json-server --help` for more options.
