# Docker 08 · Dockerfile Basics

Episode time in the full video: **53:33**

Before you start: create the folder and copy the files from the `files` folder here into it:

```bash
mkdir ~/nilecare && cd ~/nilecare
# copy app.py, requirements.txt, Dockerfile and Dockerfile.bad here
```

### The project

```bash
mkdir ~/nilecare && cd ~/nilecare
ls
cat app.py
cat requirements.txt
```

### Your first Dockerfile

```bash
cat Dockerfile
```

### Build

```bash
docker build -t nilecare-api:1.0 .
docker images nilecare-api
```

### Run

```bash
docker run -d --name api -p 5000:5000 nilecare-api:1.0
curl localhost:5000
docker exec api pwd
docker exec api ls
```

### ENV: a default value

```bash
docker run -d --name api2 -p 5001:5000 -e APP_NAME=Clinic-2 nilecare-api:1.0
curl localhost:5001
```

### CMD: can be overridden at run time

```bash
docker run --rm nilecare-api:1.0 python --version
```

### The cache

```bash
sed -i 's/Hello from/Welcome to/' app.py
docker build -t nilecare-api:1.1 .
cat Dockerfile.bad
docker build -f Dockerfile.bad -t nilecare-api:bad .
sed -i 's/Welcome to/Hello from/' app.py
docker build -f Dockerfile.bad -t nilecare-api:bad .
docker rm -f api api2 && rm Dockerfile.bad
```
