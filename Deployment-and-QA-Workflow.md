## Story creation and start

* PM Complete story with as much detail as possible ('As a..., I want..., So that...')
* Developer [estimates the story](https://github.com/rotati/wiki/wiki/Story-estimates-in-Pivotal-Tracker), clicks 'Start' and begins work.

## Story completion, pull request, code review

* Developer Finish and submit Pull request to the Master branch 
* Code is reviewed by code reviewer and when complete will notify the developer.

## Deployment to Staging

* Developer merges the feature into the Master branch (which will trigger an auto deploy to the Staging environment).

## QA Process in Staging

* Notify QA with a comment in the story like '@panha here are the links: + adds screen shots from Staging if necessary')
   * QA Tests feature
   * QA will comment back to the developer if feature is not working / not delivered as expected. Some reasons are: not following '[Design Principals](https://github.com/rotati/wiki/wiki/Design-Principals)', does not follow expected requirements, breaks or crashes app etc.
   * Writes comment '@damon QA passed' if passed QA
   * PM will write comments back to the developer to either make further changes or to deploy the feature to Production.

## Feature Branch Deployment to Production and Performance Testing

* Developer will merge stable INTO their feature branch
* Developer then deploys their branch to Production
* Feature branch deployments to Production at this point are LOCKED
* Developer checks that the Production server is still running as expected, that response times are good, error count is stable etc,etc. This should take about 10 or 15 minutes.
* IF any issues seem to be happening now (like error count shooting up rapidly) then simply deploy the stable branch back to Production and figure out what is happening using logs and further testing in Staging.
* Developer then merges their branch into the stable branch (which should trigger an auto deployment of stable to Production).
* Developer then checks the Production server again and keeps a close eye on performance, errors and so on.

## Feature testing in Production behind feature flags

* Feature is now deployed into Production and is behind a feature flag
* Anyone at Rotati can test the feature
* Specific users of the clients team can also be given access to test the feature
* Once the feature is approved by the client the story can be finally Accepted (and the feature flags removed - see below)! Yay!

## (Optional) % Rollout to a random group of users

### TBA

## Removing feature flags from Production

* Developer will branch from stable branch
* Developer will remove the feature flags for this feature
* Developer will branch deploy to production
* Developer will perform some performance and error checking as mentioned above
* Developer will merge their branch into stable, thus triggering a deployment of stable to Production which essentially will make the new feature live to all (since the feature flag has been removed).

# Application Demos

* Demo the application to the entire team periodically so that everyone is on the same page
* Demos allow for cross team collaboration, ideas and knowledge sharing
* During the demo remember to update the ScoreCard in [Stemware](http://stemware.io)

# NOTES

Do not leave too many stories in a 'Delivered' state (that is pending 'Accepted / Rejected') for too long because:

* It reduces the Velocity (in Pivotal Tracker), 
* Increases the likelihood that the app is not being developed in the correct / expected way
* Increases stress levels of the project manager to have to review too many stories 
* Increases the chances of stories being rejected and then having to halt progress on moving forward in the backlog
* Will increase the estimates being off by a few days (maybe weeks)
* Reduces the motivation of the team since they like to see their work accepted as soon as possible

The best way to keep the team on track and motivated is to review their work at your earliest possible convenience. I suggest *checking in with the team at least twice per week* to do this. Have a review of the backlog, progress so far, accept / reject stories. It will keep the team motivated and the project on track!