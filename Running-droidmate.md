**!!! Please note: Ensure you have built DroidMate according to the build instructions before proceeding.**

DroidMate can be compiled into an executable Jar file to be externally used.

It can also be imported as a dependency into projects for extension or executed from the IDE.

### Compiling and executing as an external Jar ###

To run DroidMate you can create an executable jar with all dependencies using:  
```
cd repo/dev/droidmate

./gradlew :projects:shadowJar
```
The executable jar will be generated under `repo/dev/droidmate/projects/command/build/libs` with the name `shadow-*-all.jar`.  

This jar can be executed using `java -jar shadow-*-all.jar`, plus command line arguments. 

If not command line arguments are provided, DroidMate will read command line arguments from a local `args.txt` file if available

### Importing as dependency into your project ###

See the dedicated [importing DroidMate as a dependency](https://github.com/uds-se/droidmate/wiki/Importing-droidmate) page for more information.

### Running from the IDE ###

**!!! Please note: this method of running DroidMate is not recommended. Instead, use the API from your Java app as described above.**

DroidMate is currently shipped with a basic set of profiles for Intellij IDEA (tested with 2017.2 and 2017.3) which can be straightly executed. They include commands to inline apps and explore.