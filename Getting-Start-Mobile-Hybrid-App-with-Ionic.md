# Getting Started Mobile Hybrid App with Ionic

## What is Ionic?
[Ionic](http://ionicframework.com) is an HTML5 mobile app development framework targeted at building hybrid mobile apps. Hybrid apps are essentially small websites running in a browser shell in an app that have access to the native platform layer. Hybrid apps have many benefits over pure native apps, specifically in terms of platform support, speed of development, and access to 3rd party code.Ionic is use angular js as framework to develop so need to know about angular js first.Ionic just UI framework only so if need to connect with mobile hardware we had to use cordova.
[Cordova](https://cordova.apache.org) is bride to connect with javasript with native language.

## Installing Ionic
First, install Node.js. Then, install the latest Cordova and Ionic command-line tools.

**[For ubuntu](https://rtcamp.com/tutorials/nodejs/node-js-npm-install-ubuntu)**
> apt-get install nodes

**For OSX by using home-brew or download [here](https://nodejs.org/dist/v0.12.7/node-v0.12.7.pkg)**
> brew install node

**After you have done with command above ([Ionic Getting Start](http://ionicframework.com/getting-started))**

> npm install -g cordova

> npm install -g ionic

## Start mobile app project with ionic

**Create project**
>ionic start <project name> <template>

>ioncic start chat tabs

**Start project**
> run ionic serve

> ionic serve -l(For ionic lab show android and iOS on browser)

**Add mobile platform (android, ios ...)**
> ionic platform add "platform name"
  <br> Or cordova platform add "platform name"
  <br> Platform: iOS, android, browser, ...

_* Note._ In this case command ionic and cordova are the same.
        When run command ionic,it will be add platform name into package.json but command cordova doesn't
**Remove platform**
> ionic platform rm "platform name"
  <br> Or cordova platform rm "platform name"
  <br>ionic platform rm ios

**Build platform**
> ionic build "platform name"
  <br> Or cordova build "platforname"

**Run mobile platform**
> ionic run "platform"

**List all platform**
> ionic platform list

**Add plugin**
> ionic plugin add "plugin package name"
<br> cordova plugin add "plugin package name"

_* Note._ In this case command ionic and cordova are the same.
      When run command ionic that plugin will be add into package.json and command cordova doesn't
**Remove plugin**
> ionic plugin rm "package name"

## How to run project with existing?

**First thing need to do**
> run: npm install
  <br>    bower install
**Restore the last component**
> run: ionic state restore

_* Note _ In this case ionic will be install all component that in package.son

**Run Project**
> ionic serve