## Description

When active, this strategy restart the exploration from the main app activity, when the current state is an "Application not responding" dialog.

## Scenario

After interacting with the app, Android automatically closes it and displays an "Unfortunately App has stopped" dialog. This strategy would then restart the app from its main activity in order for the exploration to proceed.

## Class

org.droidmate.exploration.strategy.reset.AppCrashedReset