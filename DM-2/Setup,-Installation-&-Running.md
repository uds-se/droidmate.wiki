# Setup
If you want to compile the project on your own you will need:
* Android SDK
 * set the variable ANDROID_HOME to the installation path
 * on MacOS you can simply run:
 
```
brew cask install android-sdk
AH=/usr/local/Caskroom/android-sdk/`ls /usr/local/Caskroom/android-sdk/`
echo "export ANDROID_HOME=\"$AH\"" >>${HOME}/.bash_profile
```

* Java 8
 * set JAVA_HOME varriable
* install the required Android packages
 * run `sdkmanager "build-tools;27.0.3" "tools" "platforms;android-23" "platforms;android-25" "extras;android;m2repository" "extras;google;google_play_services" "extras;intel;Hardware_Accelerated_Execution_Manager" "platform-tools"`

# Compilation & Deployment
1. after cloning the DM-2 repository switch into its directory
2. run `gradlew build`
3. deployment:
  * if you want to include DM-2 into your own project as dependency you need to deploy to maven local with `gradlew install`
  * if you want to generate a runnable jar run `gradlew shadowJar` (it will be generated in the build directory of the API module)

Then to include DM-2 into your own project you have to include the dependency, e.g. for Gradle (the version string has to be the version from the cloned DM-2 projects' gradle.build file)
```gradle
  compile group: 'org.droidmate', name: 'droidmate-2', version: '1.0-RC3'
```

# Running

You can run the Main in the API module or the runnable jar without any parameters if you put your apks in DM-2's local apks dir.
However, you most likely want to configure some behavior e.g. with 
```
java -jar DM-2.jar -config <pathToCustomConfigFile> --Selectors-actionLimit=200
```
to run with your custom configuration for 200 actions. Possible configuration parameters are listed in the default configuration *defaultConfig.properties* file in the core module.

__An example app using Droidmate as a dependency is located in the `repo/droidmate_usage_examples`__

