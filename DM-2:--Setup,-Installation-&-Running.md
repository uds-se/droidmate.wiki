# Setup
If you want to compile the project on your own you will need:
* Android SDK (with configured `ANDROID_HOME` environment variable)
* Java 8 (with configured `JAVA_HOME` environment variable)
* Python 2.7
* [Gnuplot 5.0 or newer](https://sourceforge.net/projects/gnuplot/files/gnuplot). Add `gnuplot/bin` directory to the `PATH` environment variable.
  * On Mac OS X you will have to install gnuplot together with `pdf` terminal. Using homebrew you can do this by doing `brew install gnuplot --with-cairo`.
* Android SDK packages:
  * Tools / Android SDK Platform-tools 26.0.2
  * Tools / Android SDK Build-tools
  * Android 6.0 (API 23) / SDK Platform
  * Android 7.1 (API 25) / SDK Platform
  * Extras / Android Support Repository
  * Extras / Google Play services
  * Extras / Google USB Driver (if your OS requires it)
  * Extras / Intel x86 Emulator Accelerator (HAXM Installer) (if you want to use emulator on Windows)

__Note__: In case of problems configuring Droidmate, check the Travis CI configuration file (.travis.yml) in the project's root directory.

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
