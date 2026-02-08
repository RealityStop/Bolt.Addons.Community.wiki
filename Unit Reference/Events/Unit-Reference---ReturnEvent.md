# ReturnEvent

<img width="289" height="257" alt="Screenshot 2025-09-30 141436" src="https://github.com/user-attachments/assets/3a6dc8ad-4345-4169-bd5e-dab2fdad4d1a" />

The ReturnEvent unit starts a custom event flow and prepares data to return values back to the originating trigger. It is primarily used in conjunction with the [EventReturn](https://github.com/RealityStop/Bolt.Addons.Community/wiki/Unit-Reference---EventReturn) and [TriggerReturnEvent](https://github.com/RealityStop/Bolt.Addons.Community/wiki/Unit-Reference---TriggerReturnEvent) units to manage the flow of data between events and their callers.

**Input Ports**

* **name** : The name of the event to trigger.
* **target** : The GameObject that should receive the event. If left null and the event is global, it will trigger all listeners.

**Output Ports**

* **eventData** : Provides a `ReturnEventData` wrapper containing references and argument values necessary for returning to the original trigger. Should be connected directly to the EventReturn.