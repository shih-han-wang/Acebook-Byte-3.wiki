### Intro
Docker is a software tool that allows to run an application inside a Docker container.

This is done to provide a standardised OS-like environment for an application, i.e a standard way how to deal with network requests, etc.

### Terminology
**Container**- the environment/process that will run the application
**Image**- Description of a container. When an image is being run, a container is created.
(Images vs containers https://stackoverflow.com/questions/23735149/what-is-the-difference-between-a-docker-image-and-a-container?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa)
**Dockerfile**- Configuration file. Contains commands that Docker will read and build the image accordingly. https://docs.docker.com/engine/reference/builder/#usage

### Setting up Docker for Rails
1. Install Docker https://docs.docker.com/install/

