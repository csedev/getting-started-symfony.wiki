## Symfony

### How to Create Symfony Project
symfony new my_project_directory --version="6.2.*" --webapp

The Docker files were installed with the Symfony CLI are replaced by the Docker configuration from package linked below.


### Verify Project Details

When working on an existing Symfony application for the first time, it may be useful to run this command which displays information about the project:

`php bin/console about`



## Docker

Used the Docker configuration from the following project to setup containers:
https://symfony.com/doc/current/setup/docker.html

### Starting Container

Run docker compose build --pull --no-cache to build fresh images
Run docker compose up (the logs will be displayed in the current shell)
Open https://localhost in your favorite web browser and [accept the auto-generated TLS certificate]
Run docker compose down --remove-orphans to stop the Docker containers.








