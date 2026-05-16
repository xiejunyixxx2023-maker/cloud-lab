# Cloud‑Lab
Simple cloud‑native practice project, deploy static web page with Docker & Nginx.

## Project Files
- index.html: Static web page
- Dockerfile: Build Nginx image

## Run Command
```bash
# Build image
docker build -t my-cloud-page .
# Run container
docker run -d -p 80:80 my-cloud-page