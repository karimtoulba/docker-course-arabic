# Docker 13 · Docker Compose Basics

Episode time in the full video: **1:30:13**

Before you start: copy `files/compose.yaml` to your `~/nilecare` folder.

### The file

```bash
cat compose.yaml
```

### Running it

```bash
docker compose up -d
docker compose ps
curl localhost:8000
docker run --rm --network nilecare_default alpine ping -c 1 db
docker compose logs api
```

### Making changes

```bash
sed -i 's/Hello from/Welcome to/' app.py
docker compose up -d --build
curl localhost:8000
```

### Stopping

```bash
docker compose down
docker volume ls
```
