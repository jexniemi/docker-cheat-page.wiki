Welcome to the Docker-cheat-page wiki!


## Docker build:

Builds an image from Dockerfile

`$ docker build --rm -t <name>:<optional-tag>`

* --rm removes intermediate containers
* -t is used to the container a name and an option tag

https://docs.docker.com/engine/reference/commandline/build/

## Docker run

Creates a container with specified image

`$ docker run --rm -p 8080:8081`

* --rm Automatically removes the container when it exits
* -p First specifies host's port that is used to connect to the container and the container's port that is exposed to the outside

https://docs.docker.com/engine/reference/commandline/run/#extended-description

## Running commands in Docker container:

To access docker container's command line, run:

`$ docker exec -it <container_name>`

https://docs.docker.com/engine/reference/commandline/exec/

