Welcome to the Docker-cheat-page wiki!


## Docker build:

`$ docker build --rm -t <name>:<optional-tag>`

Builds an image from Dockerfile

* --rm removes intermediate containers
* -t is used to the container a name and an option tag

https://docs.docker.com/engine/reference/commandline/build/

## Creating a container with specified image

`$ docker run --rm`

* --rm Automatically removes the container when it exits

## Running commands in Docker container:

To access docker container's command line, run:

`$ docker exec -it <container_name>`

https://docs.docker.com/engine/reference/commandline/exec/

