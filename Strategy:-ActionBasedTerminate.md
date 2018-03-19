## Description

This strategy terminates the exploration when a predefined number of actions has been performed.

**This strategy can be activated with the `-actionsLimit` parameter. Setting the parameter to 0 deactivates it.**

## Scenario

Assume that, an experiment must perform *N* actions and then terminate. By activating this strategy, DroidMate will automatically close the exploration after the *N*th action.

## Class

org.droidmate.exploration.strategy.termination.ActionBasedTerminate


