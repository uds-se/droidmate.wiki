DroidMate can be deployed as a runnable Jar or as a project dependency.

## As a Runnable Jar

If you want to generate a runnable jar run `gradlew shadowJar` (it will be generated in the build directory of the API module [`repo/projects/pcComponents/API/build/libs`])

## As a project dependency

If you want to include DM-2 into your own project as dependency you need to deploy to maven local with `gradlew install`

Then to include DM-2 into your own project you have to include the dependency, e.g. for Gradle (the version string has to be the version from the cloned DM-2 projects' gradle.build file)

```gradle
  compile group: 'org.droidmate', name: 'droidmate-2', version: '1.0-RC4'
```

If you prefer to use the up-to-date version from Jitpack you can use the following commands:

```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

compile "com.github.uds-se.droidmate:droidmate-2:master-SNAPSHOT"
```