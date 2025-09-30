# OnReturned

<img width="274" height="238" alt="Screenshot 2025-09-30 141531" src="https://github.com/user-attachments/assets/e8f8a5b1-fbf1-44b7-9e3b-5b9b1d5d19b8" />

Triggers when an object is returned to a specified object pool.

**Input Ports**

* **Pool** : The object pool to listen to.

**Output Ports**

* **Result** : The object returned to the pool.

**Behavior**

This unit is part of the Object Pool system. When an object is returned to the specified pool, this event fires and outputs the returned object. Useful for managing pooled objects and responding immediately when they are recycled.