For all new projects here is the process we should follow to get up and running (based on:
[https://www.devmynd.com/guidebooks/project-inception-checklist/] (https://www.devmynd.com/guidebooks/project-inception-checklist/))
###Project Management and Communication

* Set up a Google Drive folder which can be shared among the project team and the client.
* Set up another Google called "Private Docs" under the project folder for the Proposals and Agreement and other confidential documents.
* Create a mailing list that forwards email to all members of the project team. Client's can just CC this email address ensuring that communications are never lost.
* Create a Gmail filter for the project
* Start a Pivotal Tracker board, even if the project is small.
* [OPTIONAL - depends on team size] Set up a Slack room and make sure all members of the project and client teams are invited. 
* [OPTIONAL] Integrate new Git Pull Requests and Delivered Pivotal Tracker stories to the Slack channel. Visit the [Slack Integration Directory](https://rotati.slack.com/apps), select the app you want to integrate with (e.g. Pivotal) and follow the instructions.
* [OPTIONAL] Make sure the time tracking and invoicing is set up in Toggl.
* Add client team members' names, roles, and contact info (email, phone) to Stemware
* Create a shared calendar and add important project dates and team outages.
* Create a new project in the [Rotati Balsalmiq Site](http://rotati.mybalsamiq.com)
* Setup AWS as required and make sure a Billing Alarm is configured!
* Set up a Project in Stemware

###Technical Tools

* Setup Github
* Set up continuous integration with automated deployments to a staging environment on successful builds. For Rails projects we use Codeship.
* Automate the production deployment process and make sure all members of the project team have access to deploy. This could be a Rake or Capistrano task, or for more complex projects could be a Chef recipe.
* Set up exception monitoring using AppSignal for Ruby projects (see default Pivotal Tracker stories below)
* Import the default set of new project stories into Pivotal Tracker (file [Seed Pivotal Tracker Stories for New Projects](https://docs.google.com/spreadsheets/d/1-WWRKO9R_EO0eXe4kplX0N6BmipBXWQf0gxJtKVFO80/edit#gid=0))

###Practices

* Have a kickoff meeting with all of the stakeholders (client folks, implementation team, business owners, etc). Dedicate an hour, have lunch together afterwards.
* Hold an internal inception meeting to discuss project risks, mitigations, answer questions and concerns, etc.
* Make sure everyone involved has access to the project roadmap and understands the timelines.
* Define a day­-one deliverable. "What can we ship to staging or production on the first day of the project?"
* Start a developer setup guide that can be used to on-­board new team members. If possible, set up a Vagrant or Docker VM for the development environment.