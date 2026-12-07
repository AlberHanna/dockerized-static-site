# dockerized-static-site

A small static site served from an Nginx container. This is a practice repo for the Docker
basics: writing a Dockerfile, building an image, running a container and publishing a port.

## What is in here

    dockerfile      # nginx:alpine, copies the site into /usr/share/nginx/html
    index.html      # the page being served
    .dockerignore   # keeps the build context small

## Build and run

    docker build -t dockerized-static-site .
    docker run -d --name static-site -p 8080:80 dockerized-static-site

Then open http://localhost:8080.

## Stop and clean up

    docker stop static-site
    docker rm static-site
    docker rmi dockerized-static-site

## Notes

- The image is based on `nginx:alpine`, which keeps it small.
- `EXPOSE 80` documents the port the container listens on; the host port is set with `-p`.
- The Dockerfile is named `dockerfile` here; `docker build -f dockerfile .` works with that
  name, or rename it to `Dockerfile` and the `-f` flag is no longer needed.
