# TriggerGlobalDefinedEvent

<img width="368" height="232" alt="Screenshot 2025-09-30 141421" src="https://github.com/user-attachments/assets/229873e2-ef0c-461f-ae42-72989bfe47e6" />

Triggers a global event to all Global Defined Events listening for a specific type.

**Input Ports**

* **enter** : Executes this node to trigger the global defined event.
* Additional inputs are dynamically created based on the event type and allow passing values to the event's fields or properties.

**Output Ports**

* **exit** : Executed after the global defined event has been triggered.