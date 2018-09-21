Welcome to the Docker-cheat-page wiki!


## Docker build:

`$ docker build --rm -t <name>:<optional-tag>`

Builds an image from docker file

* --rm removes intermediate containers
* -t is used to the container a name and an option tag

https://docs.docker.com/engine/reference/commandline/build/

## Running commands in Docker container:

To access docker container's command line, run:

`$ docker exec -it <container_name>`

https://docs.docker.com/engine/reference/commandline/exec/

