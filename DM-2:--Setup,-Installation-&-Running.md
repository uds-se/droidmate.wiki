# Setup
If you want to compile the project on your own you will need:
* Android SDK
* Java 8
* TODO check & update [original requirements](https://github.com/uds-se/droidmate/wiki/DroidMate(original):-Building) 

# Compilation & Deployment
1. after cloning the DM-2 repository switch into its directory
2. To import DroidMate on different projects it is recommended to install it into a local Maven repository and use it as a local dependency.
That can be done automatically throught Gradle with the following command:
`gradlew build install`
3. deployment:
  * if you want to include DM-2 into your own project as dependency you need to deploy to maven local with `gradlew publishToMavenLocal`
  * if you want to generate a runnable jar run `gradlew shadowJar` (it will be generated in the build directory of the API module)

Then to include DM-2 into your own project you have to include the dependency, e.g. for Gradle (the version string has to be the version from the cloned DM-2 projects' gradle.build file)
```gradle
  compile group: 'org.droidmate', name: 'droidmate-2', version: '1.0-RC1'
```

# Running
You can run the Main in the API module or the runnable jar without any parameters if you put your apks in DM-2's local apks dir.
However, you most likely want to configure some behavior e.g. with 
```
java -jar DM-2.jar -config <pathToCustomConfigFile> --Selectors-actionLimit=200
```
to run with your custom configuration for 200 actions. Possible configuration parameters are listed in the default configuration *defaultConfig.properties* file in the core module.
