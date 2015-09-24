##Getting Started Deploy Mobile Hybrid App To Apple TestFlight

### Create test app on iTunes connect

1. Goto [iTunesConnect](https://itunesconnect.apple.com) and create app

### Add Certificate to your OS X  [Reference Link](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/MaintainingProfiles/MaintainingProfiles.html)

__Note *__ Skip this step if you're already connect your account with xCode

1. Goto [Apple Member Center](https://developer.apple.com/membercenter/index.action)

2. Goto Identifiers session choose  _App IDs_ and create new

3. Click on Certificates and goto [certificates page](https://developer.apple.com/account/ios/certificate/certificateList.action)

4. Goto Device session click _Development_ and create new

5. Goto Provisioning Profiles session and add your device


### Connect xCode to iTunes connect

```Build iOS vai ionic: ionic build ios ```

Open ionic project with Xcode:

1. Add apple developer account > _Preferences_ > _Accounts_ tab and add

2. Goto Xcode tool bar > _Product_ > _Analyze_.This runs a full check errors on all files

3. Goto _Product_ > _Archive_ click Submit to App Store, choose your account and submit (make sure your Bundle Identifier same as app that you created)

4. Check your iTunes Connect and invite user
