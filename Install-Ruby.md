# Installing Ruby
__Choose the version of Ruby you want to install:__ 
The latest ruby version: __2.4.0__
[Check here for latest version](https://www.ruby-lang.org/en/downloads/)

__The first step is to install some dependencies for Ruby.__
## Ubuntu

```
sudo apt-get update
sudo apt-get install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev
```
__All dependencies required. if your computer already installed you can remove it__ 

### Installing RVM for ubuntu

```
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3

curl -sSL https://get.rvm.io | bash -s stable
```

After you have installed rvm, your need to reload your bash_profile.

Reload `.bash_profile` by running: `source ~/.bash_profile` on your terminal.

## OSX

__Installing Homebrew:__ 

First, we need to install [Homebrew](Homebrew). Homebrew allows us to install and compile software packages easily from source.
Homebrew comes with a very simple install script. When it asks you to install XCode CommandLine Tools, say yes.
Run the following command in your Terminal:

```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

## Installing RVM OSX
Run Command bellow to install RVM

```
curl -L https://get.rvm.io | bash -s stable --auto-dotfiles --autolibs=enable --rails
```

After you have installed rvm, you need to run `rvm -v` for make sure your installation work well.

### Install latest Ruby Via RVM
```
rvm install ruby --latest
```

## Quick Start 

Open your terminal and run following command:
```
irb
puts 'Hello World'
```

Your result should be same as bellow

```
Hello World
 => nil
```
## Done
