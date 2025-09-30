# ReturnEvent

![UnitImage](Placeholder)

The ReturnEvent unit starts a custom event flow and prepares data to return values back to the originating trigger. It is primarily used in conjunction with `EventReturn` units to manage the flow of data between events and their callers.

**Input Ports**

* **name** : The name of the event to trigger.
* **target** : The GameObject that should receive the event. If left null and the event is global, it will trigger all listeners.

**Output Ports**

* **eventData** : Provides a `ReturnEventData` wrapper containing references and argument values necessary for returning to the original trigger.