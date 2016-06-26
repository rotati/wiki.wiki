For all new projects here is the process we should follow to get up and running (based on:
[https://www.devmynd.com/guidebooks/project-inception-checklist/] (https://www.devmynd.com/guidebooks/project-inception-checklist/))
###Project Management and Communication

* Set up a Google Drive folder which can be shared amongst the project team and the client.
* Create a mailing list that forwards email to all members of the project team. Client's can just CC this email address ensuring that communications are never lost.
* Create a Gmail filter for the project
* Start a Pivotal Tracker board, even if the project is small.
* Set up a Slack room and make sure all members of the project and client teams are invited.
* Integrate new Git Pull Requests and Delivered Pivotal Tracker stories to the Slack channel
* Make sure the time tracking and invoicing is set up in Toggl.
* Build a Google spreadsheet with all project and client team members' names, roles, and contact info (email, phone) -­ share this spreadsheet with everyone.
* Set up a project report card spreadsheet.
* Create a shared calendar and add important project dates and team outages.
* Create an InVision account for sharing mockups with the client

###Technical Tools

* Setup Github
* Set up continuous integration with automated deployments to a staging environment on successful builds. For Rails projects we use Codeship.
* Automate the production deployment process and make sure all members of the project team have access to deploy. This could be a Rake or Capistrano task, or for more complex projects could be a Chef recipe.
* Set up exception monitoring Errbit for Ruby projects.
* Import the default set of new project stories into Pivotal Tracker (file [Seed Pivotal Tracker Stories for New Projects](https://docs.google.com/spreadsheets/d/1-WWRKO9R_EO0eXe4kplX0N6BmipBXWQf0gxJtKVFO80/edit#gid=0))
* Install NewRelic or other performance monitoring tools.
* Install Papertrail, Loggly, or other log synching/archiving solution.
* Install breakman
* Install rubycop
* Install dotenv Gem
* Install the latest version of Ruby
* Setup staging and production S3 buckets and install asset sync
* Ensure the staging website blocks all search robots from indexing the content
* Add sitemap xml generator
* Ensure all non 200 response code pages are branded to the clients specifications
* Monitor the site using Binary Canary
* Set up an AWS account for the client with an IAM group for the project team and set to receive billing notifications by email

###Practices

* Have a kickoff meeting with all of the stakeholders (client folks, implementation team, business owners, etc). Dedicate an hour, have lunch together afterwards.
* Hold an internal inception meeting to discuss project risks, mitigations, answer questions and concerns, etc.
* Make sure everyone involved has access to the project roadmap and understands the timelines.
* Define a day­-one deliverable. "What can we ship to staging or production on the first day of the project?"
* Start a developer setup guide that can be used to on-­board new team members. If possible, set up a Vagrant or Docker VM for the development environment.