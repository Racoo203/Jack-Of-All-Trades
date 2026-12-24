---
title: "Docker Containers"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Containers"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Docker documentation"
tags: [mlops, containers, docker]
---
## Definition
A **container** is a process that runs isolated from the rest of the system, with its own files, packages and network. An **image** is the read-only template it starts from: a minimal system, the Python version, the libraries and the code. **Docker** builds images and runs containers.

- A **Dockerfile** is the recipe.
- `docker build` turns the recipe into an image.
- `docker run` starts a container from the image.
- A **registry** (Docker Hub, GitHub, Azure) stores images to share them.

An image is to a container what a class is to an object.

## Properties
### Not a virtual machine
| | Container | Virtual machine |
|---|---|---|
| Includes | libraries and code | a complete operating system |
| Kernel | shares the host's | its own |
| Starts in | about a second | tens of seconds or more |
| Isolation | weaker | stronger |

A lock file fixes the Python packages ([[Python Project Structure]]). An image also fixes the Python version and the system libraries.

### Layers and cache
Each instruction creates a **layer**. When rebuilding, Docker reuses the layers until the first one that changed, and repeats *everything after it*. So what changes little goes first: dependencies before the code. In the example, editing `serve.py` does not reinstall the packages. If `COPY . .` came before `pip install`, every edit would.

Layers are never removed by later ones: a password copied in one instruction and deleted in the next is still in the image.

### Containers are disposable
What a container writes disappears with it. Data that must survive goes in a **volume** (`-v`), or outside: a database, cloud storage. This allows replacing or multiplying containers without losing anything.

### Good practices
- Use a fixed base version (`python:3.13-slim`), not `latest`.
- Do not run as the administrator user.
- A `.dockerignore` with `data/`, `.git` and `.venv`: whatever is in the folder is sent to the builder.
- Credentials as environment variables when it runs, never in the image.
- One main process per container.

### Reproducible, within limits
The same *image* always contains the same files. The same *Dockerfile* may not give the same image next month, if versions are not fixed. What should be kept and deployed is the image. Processors and GPU drivers belong to the host, so small numerical differences can remain.

## Examples
An image for the service in [[Model Serving API]]:
```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.lock .
RUN pip install --no-cache-dir -r requirements.lock
COPY serve.py model.joblib ./
RUN useradd --create-home app
USER app
EXPOSE 8000
CMD ["uvicorn", "serve:app", "--host", "0.0.0.0", "--port", "8000"]
```
```bash
docker build -t churn-api:3 .
docker run --rm -p 8080:8000 churn-api:3    # localhost:8080 -> port 8000 inside
```
A common mistake: with `--host 127.0.0.1` the service only listens *inside* the container, and nothing answers from outside even with the port published.

## See also
[[Model Serving API]], [[Python Project Structure]], [[CI-CD for Machine Learning]], [[Azure ML Command Jobs]], [[Virtual Memory Model]], [[System Hardening]], [[Secrets Management]], [[Azure App Service]]
