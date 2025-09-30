# ResetGraphListener

<img width="339" height="212" alt="Screenshot 2025-09-30 141628" src="https://github.com/user-attachments/assets/d60e50a6-7aeb-4515-9f9b-7e40f5e8aace" />

Resets the event listeners on the current graph by stopping and restarting them. Useful for reinitializing a graph to prevent duplicate event triggers or stale subscriptions.

**Input Ports**

* **enter** : Trigger to reset the graph listeners.

**Output Ports**

* **exit** : Fired after the graph listeners have been reset.