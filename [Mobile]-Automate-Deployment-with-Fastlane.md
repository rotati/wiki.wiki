## 1. Installing Fastlane
   `sudo gem install fastlane`

## 2. Setting up fastlane
   Navigate your terminal to your project's directory and run

   `fastlane init`

   You'll be asked to confirm that you're ready to begin, and then for a few pieces of information. To get started quickly:


   1. Provide the package name for your application when asked

      The package name could be found in `android/app/src/main/AndroidManifest.xml`

   2. Press enter when asked for the path to your json secret file

      We already had a secret file for deploying to Google Play Console. Please ask Ms. Panha about this.

   3. Answer 'n' when asked if you plan on uploading info to Google Play via fastlane (we can set this up later)

   You can see the newly created ./fastlane directory, with the following files:
- Appfile which defines configuration information that is global to your app
- Fastfile which defines the "lanes" that drive the behavior of fastlane

```
App File
# iOS 
app_identifier "com.myapp.app" # The bundle identifier of your app
apple_id "me@gmail.com" # Your Apple email address
team_id "1234ABCD"  # Developer Portal Team ID

# Android
json_key_file "./google-play-api-secret.json" # Path to the json secret file - Follow https://github.com/fastlane/supply#setup to get one
package_name "com.myapp.app" # Your Android app package
```


```
DeliverFile
# iOS
app_identifier "com.myapp.app" # The bundle identifier of your app
username "me@gmail.com" # Your Apple ID user
```


```
default_platform :ios

platform :ios do
  before_all do
    ENV["SLACK_URL"] = "https://hooks.slack.com/services/..."
  end

  desc "Submit a new Build to Apple TestFlight"
  desc "This will also make sure the profile is up to date"
  lane :alpha do
    sigh
    increment_build_number(xcodeproj: './ios/MyApp.xcodeproj') # Increment the build number
    gym(scheme: "MyApp", project: './ios/MyApp.xcodeproj') # Build the app
    pilot(skip_submission: true) # Upload the app to TestFlight
  end

  after_all do |lane|
    slack(channel: "deploys", message: "Successfully deployed new MyApp alpha update to TestFlight.")
  end
end

platform :android do
  before_all do
    ENV["SLACK_URL"] = "https://hooks.slack.com/services/..."
  end

  desc "Submit a new Alpha Build to Play Store"
  lane :alpha do
    gradle(task: 'clean', project_dir: "android/") # Clean the Gradle project
    gradle(task: "assemble", build_type: "Release", project_dir: "android/") # Build the Release APK
    supply(track: "alpha", apk: "android/app/build/outputs/apk/app-release.apk") # Upload the APK to the Play Store (alpha)
  end

  after_all do |lane|
    slack(channel: "deploys", message: "Successfully deployed new MyApp alpha update to the Play Store.")
  end
end
```
      
### 3. Deploy

Finally, you can run ```fastlane alpha ios``` to deploy to TestFlight or ```fastlane alpha android``` to deploy to Google Play Console alpha.

*_Note:_* you can create more lane or change lane name depend on agreement.