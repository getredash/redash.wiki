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
(redashvenv1) $ pip install flake8 wheel
```


# Testing your changes

There are several groups of tests you can run on your code.  Any code that is submitted via a PR will need to pass all of them before it is merged into our `master` branch.

* Lint tests - very quick testing of the layout and structure of your code.  Helps to ensure consistency through the code base
* Unit tests - Fairly quick testing of functions in the code.  Helps catch problems without needing to run the time consuming full End-to-Ene (E2E) tests
* E2E tests - This runs the entire application locally in docker containers, doing all the needed (test) setup, then runs a fairly comprehensive test suite on the whole thing.  Can take about 1/2 an hour to run, depending on the hardware its running on

The Lint and Unit tests both have a backend (Python) and front end (javascript / typescript) tests available.  The E2E tests only has one option, as it tests both the front and back end at the same time.


## Quick testing

It's fairly quick and easy to run both the lint and unit tests together.

First, make sure you've set up a virtual environment (as above), then run `make test`:

```
$ make test
./bin/flake8_tests.sh
6.0.0 (mccabe: 0.7.0, pycodestyle: 2.10.0, pyflakes: 3.0.1) CPython 3.8.10 on Linux
pip 20.0.2 from /home/jc/redashvenv2/lib/python3.8/site-packages/pip (python 3.8)
0
[lots of extra stuff here]
```

The Python lint tests (flake) generally show a *lot* of very verbose output.  We should probably fix most of them some day... :grin:

In that same `make test` run, after the flake8 Python linting it will run the Python backend unit tests:

```
========================= test session starts =========================
platform linux -- Python 3.8.17, pytest-5.2.1, py-1.11.0, pluggy-0.13.1
rootdir: /app, inifile: pytest.ini
plugins: cov-2.8.1, anyio-3.7.0
collected 736 items

tests/test_authentication.py ...................................
[etc]
============ 736 passed, 307 warnings in 111.48s (0:01:51) ============
```

At the end of those backend unit tests, it should show many tests passed and probably a lot of warnings.  There should be no errors.

Next, it will then automatically run the frontend (javascript / typescript) unit tests:

```
yarn test
yarn run v1.22.19
$ run-s type-check jest
$ tsc --noEmit --project client/tsconfig.json
$ TZ=Africa/Khartoum jest
 PASS  client/app/components/ApplicationArea/ErrorMessage.test.js
 PASS  client/app/services/auth.test.js
[etc]
 PASS  client/app/pages/users/components/ReadOnlyUserProfile.test.js
 PASS  client/app/components/queries/ScheduleDialog.test.js

Test Suites: 13 passed, 13 total
Tests:       1 skipped, 77 passed, 78 total
Snapshots:   12 passed, 12 total
Time:        3.028s
Ran all test suites.
Done in 6.23s.
```

Again, this will likely show several things passing, and possible some warnings.  There should be no errors though.


## Comprehensive E2E testing (Cypress)

TODO