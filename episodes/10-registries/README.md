# Docker 10 · Registries

Episode time in the full video: **1:09:52**

Before you start: this episode uses a version called `nilecare-api:2.2`, but the last version we built in episode 9 is `1.4`. Create it from that first:

```bash
docker tag nilecare-api:1.4 nilecare-api:2.2
```

Also replace `karimtoulba` with your own Docker Hub username.

### Docker Hub: logging in

```bash
docker login
```

### The name is the address

```bash
docker tag nilecare-api:2.2 karimtoulba/nilecare-api:2.2
docker images | grep nilecare-api
```

### Push

```bash
docker push karimtoulba/nilecare-api:2.2
docker push karimtoulba/nilecare-api:2.2
```

### Pull from another machine

```bash
docker rmi karimtoulba/nilecare-api:2.2
docker run -d --name api -p 8000:8000 karimtoulba/nilecare-api:2.2
curl localhost:8000
docker rm -f api
```

### Our own registry

```bash
docker run -d --name registry -p 5000:5000 --restart unless-stopped registry:2
docker tag nilecare-api:2.2 localhost:5000/nilecare-api:2.2
docker push localhost:5000/nilecare-api:2.2
curl localhost:5000/v2/_catalog
curl localhost:5000/v2/nilecare-api/tags/list
```

### More than one processor architecture

```bash
docker run --rm --platform linux/arm64 karimtoulba/nilecare-api:2.2
docker buildx create --name multi --use
docker buildx build --platform linux/amd64,linux/arm64 -t karimtoulba/nilecare-api:2.2 --push .
docker buildx imagetools inspect karimtoulba/nilecare-api:2.2
```
