
# Custom Nginx Website Using Docker

A personal portfolio website built with HTML and CSS, served using Nginx inside a custom Docker container.

## Technologies Used

- HTML5
- CSS3
- Docker
- Nginx (Alpine Linux)

## Project Structure

```text
nginx-project/
├── Dockerfile
└── html/
    ├── index.html
    └── style.css
```

## Build the Docker Image

```bash
docker build -t ammaar-nginx:v1 .
```

## Run the Container

```bash
docker run -d \
  --name my-website \
  -p 8080:80 \
  ammaar-nginx:v1
```

Visit the website at:

http://localhost:8080

## Useful Docker Commands

Check running containers:

```bash
docker ps
```

View container logs:

```bash
docker logs my-website
```

Stop the container:

```bash
docker stop my-website
```

Remove the container:

```bash
docker rm my-website
```

## What I Learned

- Building custom Docker images using Dockerfiles.
- Serving static websites through Nginx.
- Mapping container ports to host ports.
- Managing Docker containers.
- Updating applications by rebuilding images and replacing containers.
- Exploring Nginx configuration files.
