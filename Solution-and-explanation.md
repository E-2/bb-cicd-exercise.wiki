# Docker image (Dockerfile)

## A solution
```Dockerfile
FROM node:lts
EXPOSE 3000

WORKDIR /app

COPY . /app
RUN npm ci
RUN chmod +x bin/www

CMD ["bin/www"]
```

## Explanation
```Dockerfile
FROM node:lts
```
Use the Long Term Support version of the [official Node docker image](https://hub.docker.com/_/node/) to run the application

```Dockerfile
WORKDIR /app
```
Set the active working directory (cwd) to a predictable empty directory as we want that reliability of it being empty at a place would reference in other points
```Dockerfile
COPY . /app
```
Files won't be part of the docker image unless there is a [`COPY`](https://docs.docker.com/engine/reference/builder/#copy) or [`ADD`](https://docs.docker.com/engine/reference/builder/#add) action
Going with `COPY` as it there is no need for smart interpretation of the source string, no URL downloading or untarring
```Dockerfile
RUN npm ci
```
Dependent packages required by this NodeJS application are located in `package.json` and `package-lock.json` are installed here.
***Important note here about the difference and often a discussion of why the `package-lock.json` needs to be committed.***
The lock file specifies the exact versions of all packages required for this application.
Without it, the `package.json` is used, which doesn't set the versions as strictly, allowing the **real risk** of automated build servers installing newer or other versions of packages that the application has not been tested with.
Most programming languages have a similar locking file, PHP, Ruby, Python.
```Dockerfile
RUN chmod +x bin/www
```
For those dev teams running from (native) Windows, it is a limitation that file permissions can't be set for git commits. It will miss the executable flag on all files.
Linux/Mac users do not have that limitation but still, it is very easily forgotten and bash/sh is not always clear in it's message when trying to run a non-executable file.
```Dockerfile
CMD ["bin/www"]
```
As noted in the [readme.md](../../blob/master/readme.md), the command to is `bin/www`, so let's specify that as the command to run on start of the container.


Some might note there are no [`ENV`](https://docs.docker.com/engine/reference/builder/#env) statements to show the available environment variables.
I have chosen not to set it here as well, as 1. A default value needs to be defined while [`.env`](../../blob/master/.env) already contains some sane defaults.
# Running with docker compose (docker-compose.yml)

## A solution
```docker-compose.yml
version: '3.0'

services:
  db:
    image: mariadb
    environment:
      MYSQL_ROOT_PASSWORD: mypw
      MYSQL_DATABASE: mydb
    volumes:
      - app_db:/var/lib/mysql
  phpmyadmin:
    image: phpmyadmin
    ports:
      - 8080:80
    environment:
      PMA_HOST: db

  app:
    build: .
    ports:
      - 80:3000
    environment:
      DB_HOST: db
      DB_PW: mypw

volumes:
  app_db:
```

## Explanation

```docker-compose.yml
version: '3.0'
```
Features have and can be introduced or removed over the course of all Docker versions.
We don't need anything newer so let's set the version to a sane default

```docker-compose.yml
services:
  db:
    image: mariadb
    environment:
      MYSQL_ROOT_PASSWORD: mypw
      MYSQL_DATABASE: mydb
    volumes:
      - app_db:/var/lib/mysql
```
This application needs a MySQL compatible server.
[MariaDB](https://hub.docker.com/_/mariadb) is a popular compatible one.
We will need it running in a way the application can connect to it.

Using available environment variables made available by the docker image maintainer, that can be accomplished quite easily.
`MYSQL_ROOT_PASSWORD` can be set to the password wanted for the root user and
`MYSQL_DATABASE` sets up an empty database can be filled with the [`dump.sql`](../../blob/master/dump.sql)

To make things persistent, the location of the database files are put into a persistent volume, further explained later on.

```docker-compose.yml
  phpmyadmin:
    image: phpmyadmin
    ports:
      - 8080:80
    environment:
      PMA_HOST: db
```
To fill the database with the [`dump.sql`](../../blob/master/dump.sql) contents, one could also temporarily make the dump file available within the DB server by adding something like:
```docker-compose.yml
    volumes:
      - ./dump.sql:/mnt/dump.sql
```
to the DB service and running a `cat /mnt/dump.sql | mysql -uroot -pmypw mydb` within the container but that means adding things temporarily as not having an easy way to debug the DB state. (Unless of course you are fluent in MySQL CLI :-)

So in this case let's add a web ui to access the DB using a popular application for that, [phpmyadmin](https://hub.docker.com/_/phpmyadmin)

Services in a docker-compose.yml are available to other services by service name, so in this case the DB service is available to phpMyAdmin by the hostname `db`

To make this even a little bit more easy we can use an available environment variable named `PMA_HOST` to predefine to which DB server phpMyAdmin should connect when trying to login.

There is no firewall between services, they can freely communicate between each other.

We want to have this connectable from our local browser so we need to set a port mapping that defines on which port you can connect from your browser (in this case `8080`) and on which port phpMyAdmin listens to (port `80`).
These are decoupled.
To view it simple, think of it as a very dumb proxy that listens to port `8080` and forwards those requests to port `80` of the container.
More technical, it's not a proxy at all, it's firewall rules that are dynamicly setup that translate and forward TCP/UDP packets from port `8080` to port `80` in the container.

```docker-compose.yml
  app:
    build: .
    ports:
      - 80:3000
    environment:
      DB_HOST: db
      DB_PW: mypw
```

Still, we need to run our application. As we want to run something based of of this repo, there is no readily available docker image for that.
Instead we can specify [`build: .`](https://github.com/compose-spec/compose-spec/blob/master/build.md#build-definition) to show that this image needs to be build and run using a `Dockerfile`, as can be created using the instructions above.

For the ports and environment variables you can consult the [readme](../../blob/master/readme.md)

By default the application runs on port `3000` but as part of the exercise this needs to be made available under port `80`.
Same way as phpMyAdmin is set up above we let the container be made available locally under port `80` and forwarding all traffic to port `3000` of the container.

Using environment variables we set where the DB service is located (again, other services within the same compose file are available by their service name, in this case `db`) as well as the password for the `root` user, which should be the same as the `MYSQL_ROOT_PASSWORD` variable for the `db` service

```docker-compose.yml
volumes:
  app_db:
```

This is the persistent volume for use by the DB server.
It allows the DB server be restarted, replaced, removed without the files within that volume to be purged.
Theoretically volumes defined this way can also be mounted by multiple services and containers/replicas, allowing for shared persistent storage.