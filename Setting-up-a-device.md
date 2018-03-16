DroidMate runs on stock Android devices with enabled ADB.

* Setup an Android device, as described in the [official doc](http://developer.android.com/training/basics/firstapp/running-app.html#RealDevice). 
  * To see which Android devices DroidMate supports, consult the [list of compatible device models](https://github.com/uds-se/droidmate/wiki/Compatible-devices).

To configure the device:
  * In "Security", set "Screen Lock" to "None".
  * In "Display", set "Sleep" to max ("After 30 minutes of inactivity").
  * Enable developer options and set "Stay awake" to true.

## Testing the device connection

To check if DroidMate is working correctly with the device you can use:

```
cd repo/dev/droidmate
./gradlew testDevice_api23
```

** Note that DroidMate will fail to execute if the device screen is locked. **