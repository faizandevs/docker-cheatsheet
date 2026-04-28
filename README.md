# Docker Command Cheatsheet

A personal reference of the most important Docker commands I learned while containerizing a FastAPI + PostgreSQL application.

---

## Images

```bash
docker images                         # List all downloaded images
docker pull redis                     # Download an image without running it
docker run redis                      # Pull (if needed) + run in attached mode (Ctrl+C stops it)
docker run -d redis                   # Run in detached mode (terminal stays free)
docker run redis:7.0                  # Run a specific version (tag)
docker build -t my-fastapi .          # Build an image from a Dockerfile in current folder
```

---

## Containers

```bash
docker ps                             # List running containers
docker ps -a                          # List all containers (running + stopped)

docker stop <container_id>            # Stop a running container
docker start <container_id>           # Start a stopped container

docker run -p 8000:8000 my-fastapi    # Map host port 8000 → container port 8000
docker run -d -p 6000:6379 --name my-redis redis:7.0   # Full example: detached, named, port-mapped
```

> Always run `docker ps` after start/stop commands to confirm the state.

---

## Debugging

```bash
docker logs <container_id>            # View container logs
docker exec -it <container_id> /bin/bash   # Open a terminal inside the container
```

**Inside the container's terminal:**

```bash
ls          # List files
pwd         # Current directory
cd /        # Go to root
env         # View environment variables
exit        # Exit the container terminal
```

---

## Networking (Without Docker Compose)

To make two containers talk to each other, put them on the same Docker network:

```bash
docker network create mongo-network   # Create a custom network
```

**Start MongoDB on that network:**

```bash
docker run -d \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password \
  --net mongo-network \
  --name mongodb \
  mongo
```

**Start Mongo Express (UI) on the same network:**

```bash
docker run -d \
  -p 8081:8081 \
  -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin \
  -e ME_CONFIG_MONGODB_ADMINPASSWORD=password \
  -e ME_CONFIG_MONGODB_SERVER=mongodb \
  --net mongo-network \
  --name mongo-express \
  mongo-express
```

> Both containers must be on the same network to communicate using their `--name` as the hostname.

---

## Docker Compose

Docker Compose replaces all those long `docker run` commands with a single YAML file.

**Basic `docker-compose.yml` structure:**

```yaml
version: "3"
services:
  mongodb:
    image: mongo
    ports:
      - "27017:27017"
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=password

  mongo-express:
    image: mongo-express
    ports:
      - "8081:8081"
```

**Key commands:**

```bash
docker compose up                     # Start all services
docker compose up --build             # Rebuild images before starting (use after code changes)
docker compose down                   # Stop and remove containers
docker compose down -v                # Stop and also delete volumes (wipes DB data)
docker compose -f mongo.yaml up       # Use a specific file name with -f flag
```

---

## Project Example

This cheatsheet was built while learning Docker by containerizing a real FastAPI + PostgreSQL REST API:

[fastapi-postgres-docker](https://github.com/faizandevs/fastapi-postgres-docker)

That project uses Docker Compose to spin up the FastAPI app and a PostgreSQL database together with a single command:

```bash
git clone https://github.com/faizandevs/fastapi-postgres-docker.git
cd fastapi-postgres-docker
cp .env.example .env
docker compose up --build
```

---

## Resources

Official Docker Docs
Techword with Nana - https://www.youtube.com/watch?v=3c-iBn73dDE&t=4947s
NeuralNine — https://www.youtube.com/watch?v=XQNv0SRB0OM
