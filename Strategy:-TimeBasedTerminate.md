## Description

This strategy terminates the exploration when a predefined amount of time has elapsed.

**This strategy can be activated with the `-timeLimit` parameter. Setting the parameter to 0 deactivates it.**

## Scenario

Assume that, an experiment must be executed for *N* minutes and then terminate. By activating this strategy, DroidMate will automatically close the exploration after *N* minutes has elpased.

## Class

org.droidmate.exploration.strategy.termination.TimeBasedTerminate