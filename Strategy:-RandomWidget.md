## Description

To explore an app, DroidMate must click on widgets. Ideally, all elements in the app should be tested, thus, this strategy randomly selects widgets among those which have been *less clicked*. 

It then randomly generates a *click* or *long click* event.

## Scenario

Assumed a GUI with 3 widgets. One which have already been explored and 2 unseen. This strategy will randomly select 1 of the 2 widgets which have not yet been explored.

## Class

org.droidmate.exploration.strategy.widget.RandomWidget