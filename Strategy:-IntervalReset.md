## Description:

This strategy resets the app after if it has not been restarted for at least `N` actions. Its goal is to bring the app back to its main activity in order to allow the exploration to reach different paths. Without it, the exploration may be stuck in a single execution path.

*This strategy can be activated by the configuration parameter `-resetEvery`. To deactivate it, set the parameter value to 0*

## Scenario:

While exploring an app, DroidMate interacted with widgets which started new activities. Without a reset condition it is highly unlikely that different paths in previously reached activities will be triggered. With the reset, DroidMate has a higher chance of exploring those paths.

## Class:

org.droidmate.exploration.strategy.reset.IntervalReset