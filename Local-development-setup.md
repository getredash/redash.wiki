## Requirements

This document is being written on an Ubuntu 20.04 (with KDE) desktop, so the instructions may need some adjustment on other distributions (etc).

Ubuntu 20.04 uses Python 3.8, so that's the version of Python we'll be using (where it's needed).

# Set up the prerequisites

## Clone the Redash source code

```
$ git clone https://github.com/getredash/redash
$ cd redash
```

## Install Node Version Manager

```
$ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
```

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


## Install Docker

```
$ sudo apt install docker.io
```

# Compile and build things

## Build local redash Docker image

```
$ make compose_build
```

## TODO - Add descriptions and info for all the other make commands

## TODO - Add descriptions and info the yarn stuff (eg frontend)

## TODO - Add test setup info (Cypress, etc)