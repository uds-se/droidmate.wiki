DroidMate is developed with IntelliJ IDEA using the directory-based project format (`.idea`  directory). To work with DroidMate, IntelliJ has to be configured with all the dependencies used for daily building (e.g. JDK) plus it has to have the following:

* Gradle plugin.
* Android Support plugin.
* Kotlin plugin.

After opening an IntelliJ project (e.g. `repo/dev/droidmate`), run `Refresh all Gradle projects` from `Gradle` plugin toolbar. After this you should be able to `Build -> Make Project` and run the tests (see section below).

If you run into problems, please see the IntelliJ section in `repo/TROUBLESHOOTING.md`.