# Deployment Architecture — RunPod RTX 4090 + Docker + NextJS

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        RunPod RTX 4090 Pod                          │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                     Docker Containers                        │   │
│  │                                                              │   │
│  │  ┌────────────────────┐    ┌────────────────────────────┐   │   │
│  │  │   frontend:3000    │    │   backend:8000             │   │   │
│  │  │   NextJS (SSR)     │◄──►│   FastAPI Python           │   │   │
│  │  │                    │    │                            │   │   │
│  │  │  - React SPA       │    │  - Event Bus              │   │   │
│  │  │  - Zustand Store   │    │  - Extractors             │   │   │
│  │  │  - WebSocket Client│    │  - Brain Mapper           │   │   │
│  │  └────────────────────┘    │  - Tribe V2 / Whisper     │   │   │
│  │                            │  - WebSocket Server       │   │   │
│  │  ┌────────────────────┐    └────────────────────────────┘   │   │
│  │  │   nginx:80         │              │                       │   │
│  │  │   reverse proxy    │              ▼                       │   │
│  │  └────────────────────┘    ┌────────────────────────────┐   │   │
│  │                            │   volumes:                 │   │   │
│  │  RunPod exposes port 80   │  - sessions_data:/sessions │   │   │
│  │  → https://xxxx.runpod.io │  - models_data:/backend/models│  │   │
│  │                            │  - db_data:/backend/data   │   │   │
│  │                            └────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  GPU: NVIDIA RTX 4090 (24GB VRAM) — mounted into backend container  │
└─────────────────────────────────────────────────────────────────────┘
```

## RunPod Setup

### 1. Start Pod

Use RunPod CLI or REST API to start a pod with:
- **GPU:** RTX 4090 (24GB)
- **Template:** RunPod PyTorch 2.x (Ubuntu 22.04, CUDA 12.x)
- **Container Disk:** 50GB
- **Volume Disk:** 50GB
- **Port:** 80 (HTTP) — exposed via RunPod proxy URL

### 2. SSH Into Pod

```bash
# Get SSH command from RunPod dashboard or API
ssh -p <port> root@<pod-ip> -L 8080:localhost:80
```

### 3. Install Docker (if not in template)

```bash
curl -fsSL https://get.docker.com -o get-docker.sh && sh get-docker.sh
```

### 4. Clone Repo

```bash
git clone https://github.com/ChaitanyaDewangan/VIralMuscle_TIRIBE_V2.git
cd VIralMuscle_TIRIBE_V2
```

### 5. Build & Run

```bash
docker compose -f docker/docker-compose.yml up --build -d
```

### 6. Access

Open RunPod pod URL (e.g., `https://xxxx-xxxx.runpod.io`) in browser.

## Docker Compose Configuration

```yaml
# docker/docker-compose.yml
version: '3.8'

services:
  backend:
    build:
      context: ..
      dockerfile: docker/Dockerfile.backend
    runtime: nvidia                  # GPU passthrough
    environment:
      - NVIDIA_VISIBLE_DEVICES=all
      - CUDA_VISIBLE_DEVICES=0
      - MODEL_PRECISION=int8
      - MAX_VRAM_GB=22
    volumes:
      - session_data:/app/sessions
      - model_data:/app/backend/models
      - db_data:/app/backend/data
    ports:
      - "8000:8000"
    restart: unless-stopped

  frontend:
    build:
      context: ..
      dockerfile: docker/Dockerfile.frontend
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=http://backend:8000
      - NEXT_PUBLIC_WS_URL=ws://backend:8000/ws
    depends_on:
      - backend
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - frontend
      - backend
    restart: unless-stopped

volumes:
  session_data:
  model_data:
  db_data:
```

## Dockerfile: Backend (GPU)

```dockerfile
# docker/Dockerfile.backend
FROM pytorch/pytorch:2.1.0-cuda12.1-cudnn8-runtime

WORKDIR /app

# System deps
RUN apt-get update && apt-get install -y \
    ffmpeg \
    libsm6 libxext6 libxrender-dev \
    git \
    && rm -rf /var/lib/apt/lists/*

# Python deps
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# App code
COPY backend/ ./backend/
COPY config/ ./config/

# Models downloaded at runtime via scripts/setup.py
RUN python scripts/setup.py --download-models

# Expose FastAPI port
EXPOSE 8000

CMD ["uvicorn", "backend.ui.server:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Dockerfile: Frontend

```dockerfile
# docker/Dockerfile.frontend
FROM node:20-alpine AS builder

WORKDIR /app
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/ ./
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/package.json ./
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["npm", "start"]
```

## Nginx Config

```nginx
# docker/nginx.conf
events {}

http {
    upstream frontend {
        server frontend:3000;
    }
    upstream backend {
        server backend:8000;
    }

    server {
        listen 80;
        client_max_body_size 500M;  # Large video uploads

        # Frontend (NextJS)
        location / {
            proxy_pass http://frontend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        # Backend API
        location /api/ {
            proxy_pass http://backend;
            proxy_set_header Host $host;
        }

        # WebSocket
        location /ws/ {
            proxy_pass http://backend;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }
    }
}
```

## Data Flow on RunPod

```
1. User opens RunPod URL in browser → nginx serves NextJS frontend
2. User uploads video → POST /api/upload → FastAPI saves to /sessions/
3. Backend starts analysis on RTX 4090
4. WebSocket streams BRAIN_MAP_UPDATE → Frontend updates live
5. Analysis completes → Frontend shows report
6. All sessions persist in Docker volumes (survive pod restarts)

Internet usage: upload video (once) + download report (once)
No continuous streaming. No unnecessary data transfer.
```

## Cost Optimization

| Resource | Cost | Usage |
|---|---|---|
| RTX 4090 pod | ~$0.34/hr | Analysis + build |
| Container disk (50GB) | Included | OS + Docker images |
| Volume disk (50GB) | Included | Sessions + models |
| **Build cost** | ~$1–2 | 3–6 hours to build & test |
| **Usage cost** | ~$0.34/hr | Per analysis session |

Stop the pod when not in use to avoid idle charges. Sessions persist in Docker volumes.

## Git Workflow

All code changes pushed to: `https://github.com/ChaitanyaDewangan/VIralMuscle_TIRIBE_V2.git`

```bash
git add .
git commit -m "Phase X: description of changes"
git push origin main
```

OpenCode running on the RunPod pod handles the actual git operations.
