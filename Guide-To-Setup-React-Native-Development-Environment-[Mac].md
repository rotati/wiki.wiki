> Assuming you have installed some basic development environment. Please follow this [link](https://github.com/rotati/wiki/wiki/Guide-To-Setup-Development-Environment-%5BMac%5D) how to set it up.

### iOS

### Android (SDK installed via Android Studio, not homebrew)

##### 1. JDK

  * Download and Install JDK from their [official website](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

##### 2. Android Studio

  * Download and Install Android Studio from their [official website](https://developer.android.com/studio/index.html)

##### 3. Configure your SDK
  * Open Android Studio
  * Tools > Android > SDK Manager (Bottom Right)
  
  Click on SDK Platforms tab and make sure you select as the following:
  * Android SDK Platform-tools
  * Android SDK Platform
  * Intel x86 Atom_64 System Image
  * Intel x86 Atom System Image

  Click on SDK Tools tab and make sure you select as the following:
  * Android SDK Build-Tools
  * Android SDK Platform-Tools
  * Android SDK Tools

##### 4. Configure Emulator
  * Open Android Studio
  * Tools > Android > SDK Manager (Bottom Right)
  * Create New Android Virtual Device
  * Choose Device
  * Select System Image
  * Finish and click on green play button to run emulator
  * Question on API Level, please visit this [link](https://developer.android.com/about/index.html)

##### 5. Configure Emulator to run from command
  * Fire up your terminal and paste this script:
  `cd ~/Library/Android/sdk/tools/`
  * check available emulator, you should see your emulator name:
  `./emulator -list-avds`
  * run your emulator
  `./emulator -avd [YOUR_EMULATOR_NAME]`
  * alias to your current shell (BASH or ZSH)
  `alias emulator="cd ~/Library/Android/sdk/tools/ && ./emulator -avd [YOUR_EMULATOR_NAME]"`

[Reference](https://facebook.github.io/react-native/releases/0.23/docs/android-setup.html)