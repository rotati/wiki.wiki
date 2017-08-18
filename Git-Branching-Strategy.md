## Our branching strategy in Git

![Branch](http://gdurl.com/A-V6)

Notes for the above branch diagram.

1. Cut a new **feature branch** off the **stable branch**
1. Make changes to your new branch and commit
1. Get the latest version of the stable branch code by merging the **stable branch** branch INTO your **feature branch**
1. Submit a Pull Request for code review.
1. Once code has been reviewd and approved, merge your **feature branch** INTO **master branch** (this will trigger an automated deployment to staging environment)