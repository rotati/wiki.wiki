Let say we want to deploy code changes to Production on a daily basis. How can we do that without compromising quality? Here's a high level approach:

* Deploy each feature to a Staging environment _as soon as its ready_ to do so then clicking the 'Deliver' button on the Story and notifying QA to test.
* Having QA test that feature _as soon as they are notified_
* Having the PM Accept / Reject the story as soon as QA team notify the PM that the feature has passed the QA checks (this includes ensuring the CI server passes all specs too).
* Deploy every Accepted story at 4pm each day into Production and perform a sanity check in Production that everything is working fine (esp. the newly deployed changes).