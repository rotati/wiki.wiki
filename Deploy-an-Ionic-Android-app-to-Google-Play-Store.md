### Set environment variables

In your Ionic project run the following command (replace 'environment' with your desired environment, staging, production etc).

`gulp replace --env environment`

### Follow the instructions from the Ionic developer guides

Note: Make sure to include the 'environment' in the name of the generated apk file. For example: 'MyProjectStaging.apk'

[Ionic Developer Guides](http://ionicframework.com/docs/guide/publishing.html)

### Continue to customize the store front as shown in the Android developer guide

[Android Developer Guide](https://developer.android.com/distribute/googleplay/developer-console.html#upload-instantly-publish)

### Publishing Ionic application to Play Store
Assume that you have ionic app call my_app. This document claim to deploy your ionic app to the google play store after you point your base url in your ionic app to your rails staging or production API. 

Remove cordova console plug which is already install by default ionic
    $ cordova plugin rm cordova-plugin-console