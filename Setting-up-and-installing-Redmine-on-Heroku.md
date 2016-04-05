# How to setup Redmine 3.1.3 on Heroku

Redmine is a flexible project management web application. Written using the Ruby on Rails framework, it is cross-platform and cross-database.

Redmine is open source and released under the terms of the [[GNU General Public License v2 (GPL).]]
 
First you need to follow the following step:
### _Step 1_: **Create github repository**
***
Create your own repository or fork redmine project from remine official github site. Be aware of fork redmine from its github it will pull the latest version of redmine (3.2.X). So if you want a specific version of redmine you have to create an empty repository on github and download redmine from redmine official website (redmine.org). For this project we have downloaded the stable version 3.1.3 zip file one.
### _Step 2_: **Clone the github repository**
***
After clone the empty repository then we have to extract our redmine zip file into this empty cloned folder on our local machine. As we have redmine source code locally then we can make change and add some configuration to redmine project. Everytime we have locally change file we have commit to github  repository on master branch or what every branch that you prefer. We can use git command as below:

    $ git clone git@github.com:rotati/redmine.git
 
### _Step 3_: **Deploy to Heroku**
***
Before you can deploy your rails project to heroku be make sure have create app on heroku. For this project we have create heroku app called rotati-redmine. If we go to heroku setting of your created app you will get the githup URL for this app. This URL will be use on .git/config file in order to allow you to push from your master directory of github to heroku/master repository. 

`.git/config file`

    [core]
         repositoryformatversion = 0
         filemode = true
         bare = false
         logallrefupdates = true
    [remote "origin"]
         url = git@github.com:rotati/errbit.git
         fetch = +refs/heads/*:refs/remotes/origin/*
    [remote "heroku"]
         url = https://git.heroku.com/rotati-errbit.git
         fetch=+refs/heads/*:refs/remotes/heroku/*
    [branch "master"]
         remote = origin
         merge = refs/heads/master

Then we can use git command to deploy our app on heroku:

    $ git add .
    $ git commit -m 'something better'
    $ git push heroku master
