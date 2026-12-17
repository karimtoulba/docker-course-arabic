# Docker 09 · Dockerfile Advanced

Episode time in the full video: **1:00:48**

Before you start: copy all the files in `files` to your `~/nilecare` folder; the new Dockerfile replaces the old one. Also copy the `files/fetch` folder to `~/fetch`.

The Dockerfile in this episode changes in stages, and each stage has a ready-made file. Before each stage you'll find the command that puts it in place of the Dockerfile.

### Change one: clean shutdown

```bash
echo "gunicorn==23.0.0" >> requirements.txt && cat requirements.txt
cat Dockerfile
docker build -t nilecare-api:1.2 .
docker run -d --name api -p 8000:8000 nilecare-api:1.2
docker exec api ps -o pid,cmd
time docker stop api
tail -1 Dockerfile.shell
docker build -f Dockerfile.shell -t nilecare-api:shell .
docker run -d --name api-shell nilecare-api:shell
docker exec api-shell ps -o pid,cmd
time docker stop api-shell
docker rm api api-shell && rm Dockerfile.shell
```

### Change two: ENTRYPOINT

```bash
cat ~/fetch/Dockerfile
docker build -t fetch ~/fetch
docker run --rm fetch
docker run --rm fetch https://example.com/nothing-here
```

### Change three: ARG

Before this part: `cp Dockerfile.1.3 Dockerfile`

```bash
head -3 Dockerfile
docker build --build-arg APP_VERSION=1.3.0 -t nilecare-api:1.3 .
docker image inspect --format "{{.Config.Labels.version}}" nilecare-api:1.3
docker history --no-trunc nilecare-api:1.3 | grep APP_VERSION
```

### Change four: USER and HEALTHCHECK

Before this part: `cp Dockerfile.1.4 Dockerfile`

```bash
docker run --rm nilecare-api:1.3 whoami
tail -5 Dockerfile
docker build -t nilecare-api:1.4 .
docker run --rm nilecare-api:1.4 whoami
docker run -d --name api -p 8000:8000 nilecare-api:1.4
docker ps
docker ps
```

### Change five: the .dockerignore file

```bash
echo "DB_PASSWORD=Sup3rS3cret" > .env
docker build -t nilecare-api:1.4 .
docker run --rm nilecare-api:1.4 cat .env
printf ".env\n.git\n__pycache__\nDockerfile\n.dockerignore\n" > .dockerignore
docker build -t nilecare-api:1.4 .
docker run --rm nilecare-api:1.4 ls -a
docker rm -f api
```
