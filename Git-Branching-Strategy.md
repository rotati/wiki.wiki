## Our branching strategy in Git

![Branch](http://gdurl.com/A-V6)
1. Cut a new **feature branch** off the **stable branch**
1. Make changes to your new branch and commit
1. Get the latest version of the stable branch code by merging the **stable branch** branch INTO your **feature branch**
1. Submit a Pull Request for code review.
1. Once code has been reviewed and approved, merge your **feature branch** INTO **master branch** (this will trigger an automated deployment to the Staging environment).
1. The code is QA tested in Staging environment
1. Once QA testing is approved then merge **stable branch** INTO your **feature branch** and deploy your **feature branch** **directly to Production** for Performance testing.
1. Once the performance testing is approved merge your **feature branch** INTO **stable branch**  (this will trigger an automated deployment to the Production environment).
1. Merge **stable branch** into **master branch**.