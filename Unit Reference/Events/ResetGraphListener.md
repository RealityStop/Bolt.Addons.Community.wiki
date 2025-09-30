# ResetGraphListener

![UnitImage](Placeholder)

Resets the event listeners on the current graph by stopping and restarting them. Useful for reinitializing a graph to prevent duplicate event triggers or stale subscriptions.

**Input Ports**

* **enter** : Trigger to reset the graph listeners.

**Output Ports**

* **exit** : Fired after the graph listeners have been reset.