# Guide for setup development environment:

### Install Xcode
You have two options to choose, but I would like to recommend the first option since you got a Mac.
1. Install Xcode from the Mac App Store.
2. Install Xcode Command Line Tools directly from terminal below: Open your terminal or any command line tools of your choices and run the command below:

### Install Homebrew
Why we need to install homebrew? Homebrew is a package manager for OS X that allows a user to easily install software or development dependencies on the Mac as well as help to correct environment PATH for you . [Reference](https://www.quora.com/What-is-Homebrew-for-OS-X)

To install homebrew you need fire your terminal and paste the script below:

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

In case if the script above don’t work, visit [website](https://brew.sh) official website and follow the instruction.

Assuming that you have successfully installed homebrew, now fire up your terminal and paste the script below to test it:

`brew -v`

Approximated result

`Homebrew 1.x.x`

To make sure Homebrew is feeling alright, type:

`brew doctor`

If it asks you to run brew update, do so.

### Install Git
Make sure you got homebrew working before run the script below

`brew install git`

To verify your installation run:

`git --version`

Approximate expected result

`git version 2.x.x`

> Option : Configure Git
>
> Fire up your Terminal:
>
> `git config --global user.name "Your Actual Name"`
>
> And then type:
>
> `git config --global user.email "Your Actual Email"`
>
> To verify your configuration, type:
>
> `git config -l`

### Where to go next?
- For setup Ruby on Rails development please follow this link
- For setup React Native development please follow this link

### Just options
- Change Shells, from bash to zsh

 Why Zsh is Cooler than Your Shell? Check this [website](https://www.slideshare.net/jaguardesignstudio/why-zsh-is-cooler-than-your-shell-16194692)

 Follow this [website](https://salrocks.com/2017/06/22/oh-my-zsh-on-macos-sierra/) will guide you how to change from bash (default shell on MacOS) to zsh.

- iTerm 

My terminal of choice is iTerm, you can download it for free from their [official website](https://www.iterm2.com/downloads.html)

- Command Aliases

 eg. Assuming that you fire up your terminal and you want to run rails server and you may run: 

`rails s`  

for alias, its easily to config your command of your choice. For my case, I just config the variable in the .bashrc or .zshrc to rs=“rails s”. So If I want to run rails server I just type:

`rs`

 Follow this [website](https://www.digitalocean.com/community/tutorials/an-introduction-to-useful-bash-aliases-and-functions) how to set it up. 