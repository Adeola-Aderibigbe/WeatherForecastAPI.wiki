## What is a Dockerfile?
A Dockerfile includes commands that are used to generate docker images.

***
A docker file supports these environment variables :

- **FROM:** This is first instruction that initialises a new build stage and sets the base image.
- **COPY :** This instruction copies new files or directories and add them to the file system of the container of the path.
- **ENV:** An instruction sets the environment variable.
- **EXPOSE:** An instruction that informs docker that the container listens on the specified network ports at runtime.
- **RUN :** This is an instruction that will execute any commands and commit the results.
- **ENTRYPOINT**: An instruction used to configure a container that will run as an executable.
- **WORKDIR**: This is an instruction that sets the working directory for any other instructions.

and lots more.