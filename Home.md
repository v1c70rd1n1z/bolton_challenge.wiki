# Installation Guide

## Requirements

* [Git](https://git-scm.com/downloads)
* [Docker](https://docs.docker.com/install/)
* [Docker-Compose](https://docs.docker.com/compose/install/)

## Getting Started
1. Choose a folder for your workspace. We will call it {{installationFolder}}
2. Go to {{installationFolder}} and run `$ git clone https://github.com/v1c70rd1n1z/bolton_challenge.git`
3. Run `$ cd bolton_challenge/`
4. Run `$ sudo groupadd docker`
5. Run `$ sudo usermod -aG docker $USER`
6. Run `$ newgrp docker`
7. Run `$ sudo make setup`. Go grab some coffee.
8. Run `$ docker ps` and get the container ID for boltonchallenge_app
9. Run `$ docker exec -it CONTAINER_ID bash`
10. Inside the container run `# composer install`. Go grab more coffee.
11. Check the url in your broswer navigator: `http://localhost` and see `Lumen (6.0.2) (Laravel Components ^6.0)`
12. Check the url in your broswer navigator: `http://localhost:8080` and see PhpMyAdmin page
13. Set the content below on {{installationFolder}}/bolton_challenge/.env file:
> DB_CONNECTION=mysql

> DB_HOST=database

> DB_PORT=3306

> DB_DATABASE=ms_bolton

> DB_USERNAME=admin

> DB_PASSWORD=admin
14. Inside the container run `# php artisan migrate`
15. On Postman run the endpoint: **POST** http://localhost/nfe/receive and see the Status 204 (No Content) response
16. Go to PhpMyAdmin and login with admin/admin
17. Go to ms_bolton database and get one key from electronic_invoices data. We will call it {{nfeAccessKey}}
18. On Postman run the endpoint **GET** http://localhost/nfe/{{nfeAccessKey}} and check the document value

Now you can get the XML you want based on the acess key from the previously imported ones.

Enjoy ;)

