## Docker With Symfony

Currently being developed using the Docker with Symfony package:
https://symfony.com/doc/current/setup/docker.html

### Instructions for Docker with Symfony

Run docker compose build --pull --no-cache to build fresh images
Run docker compose up (the logs will be displayed in the current shell)
Open https://localhost in your favorite web browser and [accept the auto-generated TLS certificate]
Run docker compose down --remove-orphans to stop the Docker containers.


## Creating new Symfony project
symfony new my_project_directory --version="6.2.*" --webapp

Docker files were installed with the Symfony CLI, but these are likely redundant if using the Docker with Symfony project above.

## Getting project details

When working on a existing Symfony application for the first time, it may be useful to run this command which displays information about the project:

`php bin/console about`



