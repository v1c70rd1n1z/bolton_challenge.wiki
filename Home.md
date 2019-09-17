# Installation Guide

## Requirements

* [Git](https://git-scm.com/downloads)
* [Docker](https://docs.docker.com/install/)
* [Docker-Compose](https://docs.docker.com/compose/install/)

## Getting Started
1. Choose a folder for your workspace. We will call it {{installationFolder}} (we suggest `/home/$$USER$$/workspace`)
2. Go to {{installationFolder}} and run `$ git clone https://github.com/v1c70rd1n1z/bolton_challenge.git`
3. Run `$ cd bolton_challenge/`
4. Run `$ sudo groupadd docker`
5. Run `$ sudo usermod -aG docker $USER`
6. Run `$ newgrp docker`
7. Run `$ make setup`. Go grab some coffee.
8. Run `$ docker ps` and get the CONTAINER_ID for boltonchallenge_app
9. Run `$ docker exec -it CONTAINER_ID bash`
10. Inside the container run `# composer install`. Go grab more coffee.
11. Check the url in your browser navigator: `http://localhost` and see `Lumen (6.0.2) (Laravel Components ^6.0)`
12. Check the url in your browser navigator: `http://localhost:8080` and see PhpMyAdmin page
13. Inside the container run `# chmod -R 777 storage .env`
13. Check the url in your browser navigator: `http://localhost/api/documentation` and see Swagger documentation
13. Set missing env variables below on {{installationFolder}}/bolton_challenge/.env file:
> DB_PASSWORD=admin

> ARQUIVEI_X_API_ID

> ARQUIVEI_X_API_KEY

For api ID and KEY, please get it from bolton challenge since it's a sensitive information.

14. Inside the container run `# php artisan migrate`
15. Go to `http://localhost/api/documentation` and
* Try the Receive endpoint
* Try the List endpoint. Grab one of the returned keys.
* Try the Show endpoint with the grabbed returned key as an input parameter. See the respective value.

Now you can get value you want based on the imported key from the ArquiveiApi receiver. The application is automatically handling the non-duplication data based on key as a unique information for NFe.

Enjoy ;)

