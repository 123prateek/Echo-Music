# 🎵 Echo Music — Full‑Stack Music Streaming App

A clean, container‑friendly music streaming web app where users can **sign up**, **play tracks**, **browse artists**, **create & rename playlists**, and **persist activity to the database** so it’s all there when they come back.

> This README is tailored for Ubuntu users and GitHub flows. It includes both **Docker Compose** and **local dev** instructions, plus **Git** tips for first push (HTTPS token & SSH), and fixes for common errors like *“Network Error”* and playlist service not starting.

---

## ✨ Features

- 🔐 Authentication (sign up / log in / JWT session)
- 🎧 Player with seek bar, elapsed/total duration
- 👨‍🎤 Artist pages (list songs by artist)
- 📚 Your Library (liked songs, saved playlists)
- ✅ Playlists: create, **rename**, **add/remove songs**, delete
- 💾 All actions **persist to DB**
- 🐳 Optional **Docker Compose** setup for quick start
- 🧪 Basic testing scripts (extensible)
- 🧭 API health & status endpoints

---

## 🗂️ Repository Structure (suggested)

```
music-streaming-app/
├─ client/                # React/Vite app (UI)
├─ server/                # Node.js (Express/Nest/Fastify) REST API
├─ playlist-service/      # (optional) microservice for playlist ops
├─ upload-service/        # (optional) media ingestion
├─ nginx/                 # (optional) reverse proxy
├─ docker-compose.yml
├─ .env.example
└─ README.md
```

> If your project is single‑repo monolith (client+server together), adapt paths accordingly. Keep service names in `docker-compose.yml` in sync.

---

## 🧰 Prerequisites (Ubuntu)

- Git `sudo apt update && sudo apt install -y git`
- Node.js LTS (via nvm recommended)
- Docker & Docker Compose *(optional but recommended)*
- A running database (PostgreSQL or MongoDB — match your server’s driver)

### Install Node via NVM
```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
exec $SHELL
nvm install --lts
nvm use --lts
```

### Install Docker (optional)
```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release; echo $VERSION_CODENAME) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker $USER && newgrp docker
```

---

## ⚙️ Environment Variables

Copy `.env.example` to `.env` in each service you run and fill in values.

**Server (`server/.env`)** example:
```
PORT=4000
NODE_ENV=development

# Choose one stack. Example for PostgreSQL:
DATABASE_URL=postgresql://username:password@db:5432/echo_music

# JWT
JWT_SECRET=change-me
JWT_EXPIRES_IN=7d

# CORS
CLIENT_ORIGIN=http://localhost:5173

# File storage
UPLOAD_DIR=./uploads
```

**Client (`client/.env`)** example (Vite):
```
VITE_API_BASE_URL=http://localhost:4000
```

**Docker Compose `.env`** (project root, optional):
```
POSTGRES_USER=echo
POSTGRES_PASSWORD=echo_pw
POSTGRES_DB=echo_music
```

---

## ▶️ Running with Docker Compose (recommended)

From repo root:
```bash
docker compose up --build
```
Then open:
- **Client**: http://localhost:5173
- **API**: http://localhost:4000/health

> If you see “the attribute `version` is obsolete” from Compose, you can safely remove the `version:` line from `docker-compose.yml` (Compose v2 ignores it).

**Common Compose services** (example):
- `db` (PostgreSQL)
- `server` (Express/Nest backend)
- `client` (Vite/React dev server)
- `playlist-service`, `upload-service` (optional microservices)
- `nginx` (optional reverse proxy)

**Restart a single service**
```bash
docker compose restart server
```

**View logs**
```bash
docker compose logs -f server
```

---

## ▶️ Local Development (without Docker)

### Install deps
```bash
# client
cd client
npm install
npm run dev  # http://localhost:5173

# server (in a second terminal)
cd ../server
npm install
npm run dev  # e.g., http://localhost:4000/health
```

> Make sure your DB is running and `DATABASE_URL` in `server/.env` points to it.

---

## 🧪 Quick Test (optional)

```bash
# server
cd server
npm test

# client
cd ../client
npm test
```

---

## 🔁 Core Workflows

### Authentication
- `POST /auth/signup`
- `POST /auth/login`
- `GET /auth/me` (requires Bearer token)

### Playlists
- `POST /playlists` → create
- `PATCH /playlists/:id` → rename
- `POST /playlists/:id/tracks` → add song
- `DELETE /playlists/:id/tracks/:trackId` → remove song
- `DELETE /playlists/:id` → delete

### Artists & Tracks
- `GET /artists` → list artists
- `GET /artists/:id/tracks` → songs by artist
- `GET /tracks/:id/stream` → stream audio

> Ensure client uses the above endpoints. All mutating endpoints should return updated playlist/user state so UI stays in sync.

---

## 🧩 Player Notes (Duration, Seek Bar)

- Use the `<audio>` element’s events: `loadedmetadata`, `timeupdate`, `ended`.
- Derive **total duration** from `audioRef.current.duration` after `loadedmetadata`.
- Derive **current time** from `audioRef.current.currentTime` on `timeupdate`.
- Always guard with `isFinite(value)` before formatting mm:ss.

---

## 🧱 Database Model (example, PostgreSQL)

- `users(id, email, password_hash, created_at)`
- `artists(id, name)`
- `tracks(id, artist_id, title, duration_ms, url)`
- `playlists(id, user_id, name, created_at)`
- `playlist_tracks(playlist_id, track_id, position)`
- `likes(user_id, track_id)`

> Use migrations (Prisma/Knex/TypeORM) to keep schema synced.

---

## 🚀 Deploy (quick ideas)

- **Docker** images → push to GHCR / Docker Hub → run on a VPS (UFW + Caddy/Nginx).
- **Client** → Netlify/Vercel → point to API base URL.
- **Server** → Render/Fly/Hetzner/EC2 with Docker Compose.

---

## ⤴️ First Push to GitHub (Ubuntu)

Inside your project directory:

```bash
git init
git add .
git commit -m "Initial commit"
```

### If `origin` already exists, just fix it:
```bash
git remote -v
git remote set-url origin https://github.com/123prateek/Echo-Music.git
```

### Push via HTTPS + PAT
GitHub blocks account passwords for Git over HTTPS. Use a **Personal Access Token**:

```bash
git branch -M main
git push -u origin main
```
When prompted:
- **Username**: `123prateek`
- **Password**: *paste your personal access token* (with `repo` scope).

To store credentials:
```bash
git config --global credential.helper store
```

### Push via SSH (recommended)
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
# Add the printed key to GitHub → Settings → SSH and GPG keys
git remote set-url origin git@github.com:123prateek/Echo-Music.git
git push -u origin main
```

---

## 🛠️ Troubleshooting

### 1) `error: remote origin already exists.`
Fix:
```bash
git remote set-url origin https://github.com/123prateek/Echo-Music.git
# or
git remote remove origin && git remote add origin https://github.com/123prateek/Echo-Music.git
```

### 2) `Invalid username or token. Password authentication is not supported`
Use a **Personal Access Token** or SSH (see above).

### 3) `Network Error` in client
- Check `.env`:
  - `VITE_API_BASE_URL` must point to your server (e.g., `http://localhost:4000`)
- CORS: server should allow `CLIENT_ORIGIN` and include `credentials` if using cookies.
- If using Docker, confirm containers are reachable by service name (`server`) and port mapping in `docker-compose.yml`.
- Open devtools **Network** tab → confirm request URL & status.

### 4) Playlist service stops immediately
- Run logs:
  ```bash
  docker compose logs -f playlist-service
  ```
- Check its `.env` (DB URL, ports not colliding).
- Ensure `depends_on` targets are healthy (db/server).
- If it exits with code 0, it might be a worker missing a start script (`"start": "node dist/index.js"`).

### 5) Audio duration shows `0:00`
- Ensure `loadedmetadata` fires before reading `duration`.
- For streams without metadata length, show `--:--` until available.
- Avoid setting `srcObject` incorrectly; use `src` URL and call `audio.load()` when track changes.

### 6) Can’t rename playlist / add songs
- Ensure API routes exist and client calls them with auth token.
- Return updated playlist from server on `PATCH`/`POST` so UI updates immediately.
- Validate body: `{ name: string }`, `{ trackId: string }`. Respond with `400` if invalid.

---

## 🧹 Scripts (examples)

**client/package.json**
```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview --port 5173",
    "lint": "eslint src --ext .ts,.tsx",
    "test": "vitest run"
  }
}
```

**server/package.json**
```json
{
  "scripts": {
    "dev": "nodemon src/index.ts",
    "build": "tsc -p .",
    "start": "node dist/index.js",
    "lint": "eslint src --ext .ts,.tsx,.js",
    "test": "jest"
  }
}
```

---

## 🤝 Contributing

1. Fork the repo & create a feature branch.
2. Write clear commits and PR descriptions.
3. Add/adjust tests for your change.
4. Run `lint` & `test` before pushing.

---

## 📝 License

MIT © 2025 123prateek
