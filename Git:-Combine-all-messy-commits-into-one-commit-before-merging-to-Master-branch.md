# Git: Merge all messy commit into one commit before merging to Master branch

Assume we have a new branch name **capistrano-configuration** which is branched from **Master**. Inside **capistrano-configuration** branch, there are a lot of messy commits as we change a piece of code many times and deploy to the staging server with **cap staging deploy** command. 

Once we type `git log`, the commit logs will be:

```
commit 8eb3a6e68a2453e602c346d43f0c1229dc159221
Author: Someth Victory <victory.someth@gmail.com>
Date:   Tue Aug 25 14:09:31 2015 +0700

    remove unused code

commit 59e4f4290e0940da42a66673cfc026e5c8e735c9
Author: Someth Victory <victory.someth@gmail.com>
Date:   Tue Aug 25 10:57:25 2015 +0700

    change some config and update style

commit 2bf99e1d42e769e9e4029da1139cde1d83523b3e
Author: Someth Victory <victory.someth@gmail.com>
Date:   Tue Aug 25 09:48:33 2015 +0700

    update stylesheet

commit 8781bc74904c7b986d6ead74272fce48837b06a3
Author: Someth Victory <victory.someth@gmail.com>
Date:   Tue Aug 25 09:30:04 2015 +0700

    update font color black

commit 423dc810588270ac23878493b143c55c8856b8dc
Author: Someth Victory <victory.someth@gmail.com>
Date:   Tue Aug 25 09:24:15 2015 +0700

    update import stylesheet

commit d366250fe6db29bd744e006629806b770da68173
Author: Someth Victory <victory.someth@gmail.com>
Date:   Mon Aug 24 17:32:33 2015 +0700

    update style
```

As you see that the commit logs are very messy and meaningless. We still actually could merge **capistrano-configuration** into **master**, but it's not a good practice as it will pollute the commit message in **master**. 

The ideal solution is to make all the commit into only one meaningful commit message.

See the following step 

To do so, we need to create another branch from the latest branch we want our **capistrano-configuration** to be merged. In this case, **master**