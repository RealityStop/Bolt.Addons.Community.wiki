# TriggerChannelEvent

<img width="284" height="238" alt="Screenshot 2025-09-30 141615" src="https://github.com/user-attachments/assets/73d0d8ff-7aa4-4ae9-b17d-5353e4e1e321" />

The `TriggerChannelEvent` unit broadcasts an event on a specified channel. Any `OnChannelEvent` nodes listening to the same channel will be triggered when this unit executes.

**Input Ports**

* **InputTrigger** : Executes this node and sends an event to all `OnChannelEvent` nodes on the specified channel.
* **channel** : The channel to broadcast the event on.

**Output Ports**

* **OutputTrigger** : Executed after the channel event has been triggered.