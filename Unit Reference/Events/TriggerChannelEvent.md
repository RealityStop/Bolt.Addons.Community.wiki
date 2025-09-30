# TriggerChannelEvent

![UnitImage](Placeholder)

The `TriggerChannelEvent` unit broadcasts an event on a specified channel. Any `OnChannelEvent` nodes listening to the same channel will be triggered when this unit executes.

**Input Ports**

* **InputTrigger** : Executes this node and sends an event to all `OnChannelEvent` nodes on the specified channel.
* **channel** : The channel to broadcast the event on.

**Output Ports**

* **OutputTrigger** : Executed after the channel event has been triggered.