These are the steps for setting up a development environment on macOS Sonoma (14.6) ARM64.

The [asdf](https://asdf-vm.com) runtime version manager is used for installing Python and NodeJS.

# Set up the prerequisites

## Install Homebrew

Use the standard Homebrew installation approach:

```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## Install the MS SQL and MySQL clients

```
$ brew install freetds mysql-client
$ echo '# Add the MySQL client to the path, for Redash' >> ~/.zshrc
$ echo 'PATH=$PATH:/opt/homebrew/opt/mysql-client/bin' >> ~/.zshrc
```

## Install asdf

```
$ brew install coreutils curl git
$ git clone https://github.com/asdf-vm/asdf.git ~/.asdf --branch v0.14.1
$ echo '. "$HOME/.asdf/asdf.sh"' >> ~/.zshrc
$ echo 'fpath=(${ASDF_DIR}/completions $fpath)' >> ~/.zshrc
$ echo 'autoload -Uz compinit && compinit' >> ~/.zshrc
```

Then start a new terminal session so the above change is active.


## Install Docker Desktop

Download and install [Docker Desktop](https://desktop.docker.com/mac/main/arm64/Docker.dmg)

Allow Rosetta to be installed during the installation where it asks for confirmation.


### Verify docker works

```
$ docker run hello-world
```


## What else?

Probably just need to follow the Debian 12 install approach from here onwards?

* Cloning Redash source works
* Installing Python using asdf works
* Creating Python virtual environment works

### Problems

* Installing the Python dependencies for Redash throws errors.  Looks like some missing prerequisites?
  * ~MySQL client library~. Fixed
  * ~MS SQL Server client library (pymssql)~. Fixed
  * What else?

Further stuff is TBD