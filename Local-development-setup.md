## Requirements

This document is being written on an Ubuntu 20.04 (with KDE) desktop, so the instructions may need some adjustment on other distributions (etc).

Ubuntu 20.04 uses Python 3.8, so that's the version of Python we'll be using (where it's needed).

# Set up the prerequisites

## Install needed packages

```
$ sudo apt install build-essential curl docker.io docker-compose pwgen
```

## Add your user to the "docker" group

```
$ sudo usermod -aG docker $USER
```

You'll need to log out of your desktop, then back in again, for the group change to become effective


## Clone the Redash source code

```
$ git clone https://github.com/getredash/redash
$ cd redash
```

## Install Node Version Manager

```
$ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
```

Then close and re-open your terminal window, so `nvm` is available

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

## Install Yarn 1.x

```
$ npm install --global yarn@1.22.19
```

# Compile and build things

## Generate a local .env file

```
$ echo "COOKIE_SECRET=$(pwgen -1s 32)
SECRET_KEY=$(pwgen -1s 32)
REDASH_DATABASE_URL=postgresql://postgres@postgres/postgres
REDASH_RATELIMIT_ENABLED=false" >> .env
```

## Build local redash Docker imeage

```
$ make compose_build
```

## TODO - Add descriptions and info for all the other make commands

## TODO - Add descriptions and info the yarn stuff (eg frontend)

## TODO - Add test setup info (Cypress, etc)