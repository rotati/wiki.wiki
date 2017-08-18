# Motivation

The main outcome of following this approach is so that as a team we can deploy, well tested, working features on a daily basis. It's also so that we can get much more involvement from the client or a representative of the client. Read on!

## Story creation and start

* Project Manager adds a new story with as much detail as possible ('As a..., I want..., So that...')
* Project Manager needs to keep these stories as **small as possible**. This ensures that we will be able to deploy as **often as possible**.
* Developer [estimates the story](https://github.com/rotati/wiki/wiki/Story-estimates-in-Pivotal-Tracker)
* Developer clicks 'Start' and begins work.
* Developer puts the feature behind a feature flag

## Story completion, pull request, code review

* Developer finishes the story, clicks 'Finish' 
* Developer submits a Pull request to the Master branch
* Code is reviewed by code reviewer having a constructive discussion with developer
* Eventually the code review passes and we move on!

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
* Developer clicks 'Delivered' in Pivotal Tracker.

## Feature testing in Production behind feature flags

* Feature is now deployed into Production and is behind a feature flag
* Project Manager can notify client and/or client representative to test the feature directly in Production
* Anyone at Rotati can also test the feature
* Specific users of the clients team can also be given access to test the feature
* Once the feature is approved by the client the story can be finally Accepted (and the feature flags removed - see below)! Yay!
* Project manager will click 'Accepted' on the story in Pivotal Tracker.

## (Optional) % Rollout to a random group of users

**TBA**

## Removing feature flags from Production

* Developer will branch from stable branch
* Developer will remove the feature flags for this feature
* Developer will perform a 'branch deploy' to production
* Developer will perform some performance and error checking as mentioned above
* Developer will merge their branch into stable, thus triggering a deployment of stable to Production which essentially will make the new feature live to all (since the feature flag has been removed).
* Developer will merge stable into master to update the Staging environment.

## Pivotal Tracker States

* **Unstarted** - speaks for itself!
* **Started** - developer has started working on the feature. Code lives only in Development and Git!
* **Finished** - developer has completed the feature. Code is pushed to Staging for QA testing.
* **Delivered** - feature has passed QA testing in Staging and is now pushed to Production behind a feature flag.
* **Accepted** - feature has been approved by the client in Production and the feature flag is REMOVED.
* **Rejected** - feature has been rejected by the client and requires some modifications.

## Application Demos

* Demo the application to the entire team periodically so that everyone is on the same page
* Demos allow for cross team collaboration, ideas and knowledge sharing
* During the demo remember to update the ScoreCard in [Stemware](http://stemware.io)

## Keeping the client involved and the team happy!

Do not leave too many stories in a 'Delivered' state (that is pending 'Accepted / Rejected'). To avoid this we need to ensure that the customer checks the feature as soon as possible while its behind the feature flag. 

If we delay too long for the client to give feedback then we risk the following issues:

* It reduces the Velocity (in Pivotal Tracker), 
* Increases the likelihood that the app is not being developed in the correct / expected way
* Increases stress levels of the project manager to have to review too many stories 
* Increases the chances of stories being rejected and then having to halt progress on moving forward in the backlog
* Will increase the estimates being off by a few days (maybe weeks)
* Reduces the motivation of the team since they like to see their work accepted as soon as possible
* It means the client is less engaged with the product development

Keeping the client involved ensures that we keep momentum up and expectations met!