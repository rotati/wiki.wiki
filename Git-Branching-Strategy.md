1. Cut a new **feature branch** off the **stable branch**
1. Make changes to your new branch and commit
1. Get the latest version of the stable branch code by merging the **stable branch** INTO your **feature branch**
1. Submit a Pull Request for [code review](https://github.com/rotati/wiki/wiki/Deployment-and-QA-Workflow#story-completion-pull-request-code-review).
1. Once code has been reviewed and approved, merge your **feature branch** INTO **master branch** (this will trigger an automated deployment to the Staging environment).
1. The code is [QA tested](https://github.com/rotati/wiki/wiki/Deployment-and-QA-Workflow#qa-process-in-staging) in Staging environment
1. Once QA testing is approved then merge **stable branch** INTO your **feature branch**
   1. If QA fails then you will need to go back to step 2.
1. Deploy your **feature branch** **directly to Production** for [Performance testing](https://github.com/rotati/wiki/wiki/Deployment-and-QA-Workflow#feature-branch-deployment-to-production-and-performance-testing). 
   1. **NOTE** If during the performance testing there are any issues (such as error rate increase, performance decrease etc) then simply **redeploy the stable branch to Production** to revert the change.
   1. When a feature branch is in Production then ALL feature branch deployments are LOCKED (only stable branch can be deployed).
1. Once the performance testing is approved merge your **feature branch** INTO **stable branch**  (this will trigger an automated deployment to the Production environment).
1. Merge **stable branch** into **master branch** and DELETE your **feature branch**
![Branch](http://gdurl.com/A-V6)
