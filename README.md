# Docker Crash Course

Files and commands for the free Docker course on YouTube: from zero, step by step, with no prior Linux experience needed.

📺 **Video:** https://www.youtube.com/watch?v=oMI1Y1ghgnU

## How to use this repo

- Every episode has its own folder inside `episodes`, with all the commands in the same order as the video.
- Episodes that need files, like 8, 9 and 13, have a folder called `files` with the files to copy before you start.
- The `nilecare` folder has the finished project as it looks after the last episode. To run it right away:

```bash
cd nilecare
docker compose up -d
curl localhost:8000
```

## Requirements

- A Linux machine (Ubuntu preferred), or Docker Desktop on Windows or Mac.
- Docker installed. Episode 2 shows how.

## Episodes

| # | Episode | Time in video | |
|---|---|---|---|
| 01 | Why Docker | 0:00 | — |
| 02 | Docker Architecture | 5:51 | [Commands](episodes/02-docker-architecture) |
| 03 | Your First Container | 11:37 | [Commands](episodes/03-your-first-container) |
| 04 | Inside the Container | 19:21 | [Commands](episodes/04-inside-the-container) |
| 05 | Container Lifecycle | 31:23 | [Commands](episodes/05-container-lifecycle) |
| 06 | Under the Hood | 40:11 | [Commands](episodes/06-under-the-hood) |
| 07 | Images Deep Dive | 47:44 | [Commands](episodes/07-images-deep-dive) |
| 08 | Dockerfile Basics | 53:33 | [Commands](episodes/08-dockerfile-basics) |
| 09 | Dockerfile Advanced | 1:00:48 | [Commands](episodes/09-dockerfile-advanced) |
| 10 | Registries | 1:09:52 | [Commands](episodes/10-registries) |
| 11 | Storage and Volumes | 1:16:56 | [Commands](episodes/11-storage-and-volumes) |
| 12 | Networking | 1:24:19 | [Commands](episodes/12-networking) |
| 13 | Docker Compose Basics | 1:30:13 | [Commands](episodes/13-compose-basics) |

## Important notes

- **The `/health` route:** the HEALTHCHECK in episode 9 calls this route. The `app.py` in this repo includes it; those are two lines not shown in the video. Without them the container will be `unhealthy`.
- **Episode 10:** uses `nilecare-api:2.2`. Create that version from `1.4` with the command at the top of the episode's folder.
- **Episode 10 at 5:03 into the episode:** there is a sentence about "the upcoming scenario". Ignore it.
- **Output:** the IDs, sizes and IPs you see will differ from the video. That's normal.

## The full course

Advanced Docker Compose, security, running Docker in production, troubleshooting, and CI/CD:
[Full course link]

---

[@karimtoulba](https://www.instagram.com/karimtoulba)
