## Pull Your First Docker Image
Congratulations on starting your journey on docker, before we dive into creating docker files and images for applications. Let's create a simple HelloWorld application.
> [!NOTE]
> Syntax highlighting in the new callout.
>
> [!NOTE]
> The commands displayed should be executed on command line

Download and install [Docker](https://docs.docker.com/desktop/) if you haven't already.After docker has been installed and running.

- ### Using the command docker pull, we can pull any image from a registry.
  #### Usage
  This will pull the default tag (latest) of the docker image.
  ``` 
  docker pull image_name
  ```
  To pull the docker image with a tag
  ```
  docker pull image_name:2023
  ```
  #### Pull latest hello-world image from the registry
  ```
  docker pull hello-world
  ```

- ### Create and run a named container from the image
  #### Usage
  ```
  docker run --name name_of_container image_name
  ```
  #### Create first_docker_app container from the hello world image
  ```
   docker run --name first_docker_app hello-world
  ```
  #### Result
  ```
  Hello from Docker!
  This message shows that your installation appears to be working correctly.

  To generate this message, Docker took the following steps:
    1. The Docker client contacted the Docker daemon.
    2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
    3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
    4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

    To try something more ambitious, you can run an Ubuntu container with:
    $ docker run -it ubuntu bash

  Share images, automate workflows, and more with a free Docker ID:
     https://hub.docker.com/

  For more examples and ideas, visit:
  https://docs.docker.com/get-started/
  ```
