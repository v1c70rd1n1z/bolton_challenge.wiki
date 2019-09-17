# Installation Guide

## Requirements

* [Git](https://git-scm.com/downloads)
* [Docker](https://docs.docker.com/install/)
* [Docker-Compose](https://docs.docker.com/compose/install/)

## Getting Started
1. Choose a folder for your workspace. We will call it {{installationFolder}} (we suggest `/home/$$USER$$/workspace`)
2. Go to {{installationFolder}} and run `$ git clone https://github.com/v1c70rd1n1z/bolton_challenge.git`
3. Run `$ cd bolton_challenge/`
4. Run `$ make setup`. Go grab some coffee.
5. Check the url in your browser navigator: `http://localhost` and see `Lumen (6.0.2) (Laravel Components ^6.0)`
6. Check the url in your browser navigator: `http://localhost:8080` and see PhpMyAdmin page. If you want to see the database structure the credential is admin/admin.
7. Set missing env variables below on {{installationFolder}}/bolton_challenge/.env file:
> ARQUIVEI_X_API_ID

> ARQUIVEI_X_API_KEY

Please get those from bolton challenge since it's a sensitive information.
8. Go to `http://localhost/api/documentation` and:
* Try the Receive endpoint
* Try the List endpoint. Grab one of the returned keys.
* Try the Show endpoint with the grabbed returned key as an input parameter. See the respective value.

Now you can get value you want based on the imported key from the ArquiveiApi receiver. The application is automatically handling the non-duplication data based on key as a unique information for NFe.

Enjoy ;)