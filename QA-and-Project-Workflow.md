# Process:

* PM Complete story with as much detail as possible ('As a..., I want..., So that...')
* Developer [estimates the story](https://github.com/rotati/wiki/wiki/Story-estimates-in-Pivotal-Tracker), clicks 'Start' and begins work.
* Developer Finish and submit Pull request and adds the link of the Pull Request to the story
* Code is reviewed by code reviewer and when complete will notify the developer.
* Developer deploys the feature to Staging and Delivers the story in Pivotal Tracker (with comment '@panha here are the links: + adds screen shots from Staging if necessary')
   * QA Tests feature
   * Reject if feature is not working / not delivered as expected. Some reasons are: not following '[Design Principals](https://github.com/rotati/wiki/wiki/Design-Principals)', does not follow expected requirements, breaks or crashes app etc.
   * Writes comment '@damon QA passed' if passed QA
   * In some cases we may ask the client to check the feature before ...
   * PM will mark stories as Accepted / Rejected
* Demo on the release date (or 1 day before) as shown in the Release story of the project backlog. NOTE: All backlogs now must have at least 1 release story which is also added to our release calendar.
* During the demo remember to update the ScoreCard in [Stemware](http://stemware.io)
* Production Deployment and quick Sanity Check that everything is working (test the basics only).

# NOTES

Do not leave too many stories in a 'Delivered' state (that is pending 'Accepted / Rejected') for too long because:

* It reduces the Velocity (in Pivotal Tracker), 
* Increases the likelihood that the app is not being developed in the correct / expected way
* Increases stress levels of the project manager to have to review too many stories 
* Increases the chances of stories being rejected and then having to halt progress on moving forward in the backlog
* Will increase the estimates being off by a few days (maybe weeks)
* Reduces the motivation of the team since they like to see their work accepted as soon as possible

The best way to keep the team on track and motivated is to review their work at your earliest possible convenience. I suggest *checking in with the team at least twice per week* to do this. Have a review of the backlog, progress so far, accept / reject stories. It will keep the team motivated and the project on track!