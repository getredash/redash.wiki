## Requirements

This document is being written on an Ubuntu 20.04 (with KDE) desktop, so the instructions may need some adjustment on other distributions (etc).

Ubuntu 20.04 uses Python 3.8, so that's the version of Python we'll be using (where it's needed).

# Set up the prerequisites

## Install needed packages

```
$ sudo apt -y install build-essential curl docker.io docker-compose pwgen
```

## Add your user to the "docker" group

```
$ sudo usermod -aG docker $USER
```

## Clone the Redash source code

```
$ git clone https://github.com/getredash/redash
$ cd redash
```

## Install Node Version Manager

```
$ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
```

Now log out of your desktop, then back in again, for the group change to become effective and nvm to be available


## Install NodeJS version 16

Yes, it's End Of Life.  But we need to use version 16 for now until we've updated some other stuff.

```
$ nvm install --latest-npm --lts 16
$ nvm alias default 16
$ nvm use 16
```

Confirm version 16 of NodeJS is active:

```
$ nvm list
```

## Install Yarn 1.x and the NodeJS dependencies

```
$ npm install --global yarn@1.22.19
$ yarn
```

## Generate your local environment variables file

```
$ echo "REDASH_COOKIE_SECRET=$(pwgen -1s 32)
REDASH_SECRET_KEY=$(pwgen -1s 32)" >> .env
```

# Compile and build

Redash uses [GNU Make](https://www.gnu.org/software/make/) to run things, so if you're not sure about something it's often a good idea to take a look over the [Makefile](https://github.com/getredash/redash/blob/master/Makefile) which can help. :smile:


## Build the Redash front end

```
$ make build
```

## Build local Redash Docker image

```
$ make compose_build
```

On my desktop (Ryzen 5600X) that took about 12 minutes to complete the first
time.  After that though, it's much faster at about a minute and a half each time.

It's a good idea to check that the docker images were built ok.  We do that by
telling docker to show us the local "docker images", which should include
these three new ones.  It's important the "created" time shows them to be
very recent... if it's not, then they're old images left over from something
else. :wink:

```
$ docker image list
REPOSITORY         TAG       IMAGE ID       CREATED         SIZE
redash_scheduler   latest    85bc2dc57801   2 minutes ago   1.38GB
redash_server      latest    85bc2dc57801   2 minutes ago   1.38GB
redash_worker      latest    85bc2dc57801   2 minutes ago   1.38GB
```

# Start Redash locally, using the docker images you just built

```
$ make create_database
$ make up
```

The `docker-compose ps` command should show all of the docker pieces
are running:

```
$ docker-compose ps
       Name                     Command                  State                                  Ports                            
---------------------------------------------------------------------------------------------------------------------------------
redash_email_1       bin/maildev                      Up (healthy)   1025/tcp, 1080/tcp, 0.0.0.0:1080->80/tcp,:::1080->80/tcp    
redash_postgres_1    docker-entrypoint.sh postg ...   Up             0.0.0.0:15432->5432/tcp,:::15432->5432/tcp                  
redash_redis_1       docker-entrypoint.sh redis ...   Up             6379/tcp                                                    
redash_scheduler_1   /app/bin/docker-entrypoint ...   Up             5000/tcp                                                    
redash_server_1      /app/bin/docker-entrypoint ...   Up             0.0.0.0:5001->5000/tcp,:::5001->5000/tcp,                   
                                                                     0.0.0.0:5678->5678/tcp,:::5678->5678/tcp                    
redash_worker_1      /app/bin/docker-entrypoint ...   Up             5000/tcp
```

The Redash web interface should also be available at http://localhost:5001, ready to be configured:

![image](https://github.com/getredash/redash/assets/406299/9c64fab5-9188-44a1-ab4c-62c19833d9cd)


# Set up Python for local backend development

This creates a Python virtual environment, for safely installing Python libraries without affecting Python on the rest of the system

```
$ sudo apt -y install python3-venv
$ python3 -m venv ~/redashvenv1
$ source ~/redashvenv1/bin/activate
(redashvenv1) $ pip install flake8
```

## TODO - Add descriptions and info for all the other make commands

### backend-unit-tests

This starts the Redash docker containers, then runs the Python based unit tests against them.

### bash

Starts an interactive bash shell, connected to the docker container running the main Redash server.


### build

Compiles the Redash front end web interface.


### clean

Shuts down the running Redash docker containers, then removes them.


### compose_build

Builds the Redash Docker containers.  Needs the front end compiled first, otherwise the resulting Docker container will be missing most of the web interface pieces.


### create_database

Starts the PostgreSQL database container, then initialises the Redash database inside it ready for first use.


### down

Shuts down the running Redash docker containers.


### frontend-unit-tests

This runs the javascript unit tests for the front end.


### lint

This runs the Python flake8 lint testing script in [bin/flake8_tests.sh](https://github.com/getredash/redash/blob/master/bin/flake8_tests.sh)


### redis-cli

Starts an interactive session of the redis CLI with the local Redash Redis container.


### start

Starts up the local front end web server.  Useful if you want to do local frontend development, while still having the Redash backend running in docker containers.


### test

Runs the lint tests on the Python backend source code, then runs the (Python) backend and (Javascript) front end unit tests.


### test_db

This creates the test databases in the local (Redash) PostgreSQL container.


### tests

Seems to be pretty much the same as `make test`.  Needs more investigation.


### up

Starts all of the Redash docker containers.  By default it's listening on http://localhost:5001, waiting for the user to run through the initial configuration details.


### watch

TBD

## TODO - Add descriptions and info for the yarn stuff (eg frontend, yarn scripts)

## TODO - Add test setup info (Cypress, etc)