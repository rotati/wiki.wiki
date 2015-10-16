## Introduction
This guide is aimed to help you better understand how to better deal with deployments in your development workflow and provide some best practices for deployments. Sometimes a bad production deployment can ruin all the effort you invested in a development process. Having a solid deployment workflow can become one of the greatest advantages of your team.

## The Workflow
Deployments should be treated as part of a development workflow, not as an afterthought. The development workflow process will usually include at least the environment: **Development**, **Staging** and **Stable**. In this case it will look like this.

* Developers work on bugs and features in separate branches. Really minor updates can be committed directly to the stable development branch.
* Once features are implemented, they are merged into the staging branch and deployed to the Staging environment for quality assurance and testing.
* After testing is complete, feature branches are merged into the master branch.
* On the release date, the master branch is merged into stable and then deployed to the Production environment.

Let’s take a closer look at each environment to see what are the most efficient way to deploy each one of them.
     ### Development Environment
     We noticed that some teams have Development environments set up with automatic deployments on every commit or push. While this gives developers a small advantage of not installing the site or the application on their computers to perform testing locally, it also wastes a lot of time. Every tiny change must be committed, pushed, deployed, and only then it can be verified. If the change was made by mistake, a developer will have to revert it, push it, then redeploy.

Testing on a local computer removes the need to commit, push and deploy completely. Every change can be verified locally first, then, once it’s more or less stable, it can be pushed to a Staging environment for proper quality assurance testing.

We do not recommend using deployments for rapidly changing development environments. Running your software locally is the best choice for that sort of testing.