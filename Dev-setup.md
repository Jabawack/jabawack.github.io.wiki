# Change Host name on OS X
```
sudo scutil --set HostName rci
```

# Prerequisite Installations

This section contains one-time setup instructions, for getting ready for development in Navigator.

# Xcode
```
xcode-select --install
```

# Install HomeBrew
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

If homebrew breaks while installing, see if /opt/homebrew exists. If it does, you may want to remove it with the following command and try again. 
```
sudo rm -rf /opt/homebrew
```

After homebrew finishes installing, run the following two commands to add it to your PATH:
```
(echo; echo 'eval "$(/usr/local/bin/brew shellenv)"') >> /Users/tk/.bash_profile
eval "$(/usr/local/bin/brew shellenv)"



Revert to Bash shell

This only affects OSX Catalina (10.15) and above

See https://www.howtogeek.com/444596/how-to-change-the-default-shell-to-bash-in-macos-catalina

And also:  

    chsh -s /bin/bash

    export BASH_SILENCE_DEPRECATION_WARNING=1
    $ echo 'export BASH_SILENCE_DEPRECATION_WARNING=1' >> ~/.bash_profile

# Install Pyenv
```
brew install pyenv
```

If you already have pyenv installed then you should also upgrade
```
brew upgrade pyenv
```

Install the pythons we care about.  We want to install 3.10 as that is our AWS python version.  We can install our python as a non-system python so that we do not interfere with the normal system python on OSX.

List the latest 3.10 released version (not the rc release candidate version)
```
pyenv install -l | grep 3\.10\.
    Available versions:
    ...
      3.10.4
    ...
```

Install the version
```
pyenv install 3.10.4
```

Make sure that the global python stays as system. DO NOT CHANGE IT
```
pyenv global
    system
```

Verify that you have global python set as system and our project python is set as 3.8.12

    # show the current global version
    $ more ~/.pyenv/version
    system

    # show which python is being called should be system if you are outside of the project
    $ pyenv which python
    /usr/bin/python

    # why is that python being called, which file is setting the python version
    # it can be either the global one such as this one
    $ pyenv version
      system (set by /Users/glee/.pyenv/version)

    # or the local one which is set by a .python-version file in a directory
    (dev) $ pwd
    /Volumn/code/navigator-core
    (dev) $ pyenv version
    rciweb (set by /Volumn/code/navigator-core/.python-version)

Always run this after a python install, fixes the shims which intercept the python application call.

    $ pyenv rehash

Add the pyenv initializer to whichever shell is being used.  Unless you have changed that it should be set to bash:

    $ echo 'eval "$(pyenv init -)"' >> ~/.bash_profile

Install Pyenv-virtualenv

Now we’ll install some additional tools which allow pyenv to work elegantly with [virtualenvs](https://virtualenv.pypa.io/en/latest/):

    $ brew install pyenv-virtualenv pyenv-virtualenvwrapper

Add the following to .bash_profile

    $ echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bash_profile

your .bash_profile should look like this now

    $ more ~/.bash_profile

    # Needed for RCI developer install scripts
    export BASH_SILENCE_DEPRECATION_WARNING=1
    export RCI_ENV=LOCALHOST
    export PYENV_ROOT="$HOME/.pyenv"
    export PATH="$PYENV_ROOT/bin:$PATH"

    eval "$(/opt/homebrew/bin/brew shellenv)"
    eval "$(pyenv init --path)"
    eval "$(pyenv virtualenv-init -)"

Pyenv-virtualenv Commands

Restart your terminal and create the virtualenv for our web project

    $ pyenv virtualenv 3.10.4 dev
    Requirement already satisfied: setuptools in /Users/***/.pyenv/versions/3.10.4/envs/dev/lib/python3.10/site-packages
    Requirement already satisfied: pip in /Users/***/.pyenv/versions/3.10.4/envs/dev/lib/python3.10/site-packages

    $ pyenv virtualenvs
      3.10.4/envs/dev (created from /Users/***/.pyenv/versions/3.10.4)
      dev (created from /Users/***/.pyenv/versions/3.10.4)

In the future if you need to delete the virtualenv.

    $ pyenv uninstall rciweb

Activate and deactivate virtualenvs.

    $ pyenv activate dev

    # For reference only, you don't need to deactivate right now
    # pyenv deactivate dev

    # See which virtualenv is selected
    (dev) $ pyenv virtualenvs
      3.10.*/envs/dev (created from /Users/***/.pyenv/versions/3.10.*)
    * rciweb (created from /Users/***/.pyenv/versions/3.10.*)

Pyenv Commands

Check versions:

    $ pyenv versions
      system
    * 3.10.4 (set by /Users/***/.pyenv/version)
    # if it failed to set then you can manually force the setting if required
    $ echo "system" > ~/.pyenv/version

Currently selected version:

    $ pyenv version
    dev (set by /path/to/source/.python-version)

Which python is selected:

    $ pyenv which python
    /Users/***/.pyenv/versions/dev/bin/python

Installing PostgreSQL (v13)

Install PostgreSQL using homebrew and then start it.

    # install the PostgreSQL server
    $ brew install postgresql@13

    # start the PostgreSQL server AND toggle start upon machine startup
    $ brew services start postgresql@13

    # stop the PostgreSQL server
    $ brew services stop postgresql@13

    # restart the server
    $ brew services restart postgresql@13

Don’t forget to add to /.bash_profile, so that you can easily call psql from the command line:

    echo 'export PATH="/usr/local/Cellar/postgresql@13/13.10/bin:$PATH"' >> ~/.bash_profile

