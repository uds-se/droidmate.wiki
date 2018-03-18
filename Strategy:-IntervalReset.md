### Description:

This strategy resets the app after if it has not been restarted for at least `N` a specific number of actions without any reset.

 *This strategy can be activated by the configuration parameter `-resetEvery`.*

### Example:

Resets the app back to its main activity in order to allow the exploration to reach different paths. Without this strategy the exploration may be stuck in a single execution path.

### Class:

org.droidmate.exploration.strategy.reset.IntervalReset