## Description

This strategy uses a biased random strategy to select the items. The bias is given by the class membership probability of each widget, computed against a statically mined interaction model.

It then randomly generates a *click* or *long click* event.

## Scenario

Assumed a GUI with 2 widgets, a button and a text view, both on the app root node. The strategy will use the model to calculate what's the probability of each of the elements having an event. In this scenario, the button will have a higher probability of being selected then the text view.

## Class

org.droidmate.exploration.strategy.widget.ModelBased