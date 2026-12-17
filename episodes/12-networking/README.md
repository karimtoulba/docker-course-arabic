# Docker 12 · Networking

Episode time in the full video: **1:24:19**

This episode uses the `db` container from episode 11.

**Notes:**

- Your IP may differ from `172.17.0.2`; use the one you got from `hostname -i`.

### The built-in networks

```bash
docker network ls
```

### The problem

```bash
docker run -d --name api nilecare-api:2.2
docker run --rm alpine ping -c 1 db
docker exec db hostname -i
docker run --rm alpine ping -c 1 172.17.0.2
```

### The fix: our own network

```bash
docker network create nilecare-net
docker network connect nilecare-net db
docker rm -f api && docker run -d --name api --network nilecare-net nilecare-api:2.2
docker run --rm --network nilecare-net alpine ping -c 1 db
```

### Ports inside the network

```bash
docker run --rm --network nilecare-net alpine wget -qO- api:8000
```

### Isolation with networks

```bash
docker network create frontend
docker network connect frontend api
docker run --rm --network frontend alpine ping -c 1 api
docker run --rm --network frontend alpine ping -c 1 db
```

### Clean up

```bash
docker rm -f api db && docker network rm frontend nilecare-net
```
