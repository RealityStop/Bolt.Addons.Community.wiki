# OnRetrieved

<img width="310" height="271" alt="Screenshot 2025-09-30 141516" src="https://github.com/user-attachments/assets/ed47d910-36f2-4673-a898-72d99791998c" />

Triggers when an object is retrieved from a specified object pool.

**Input Ports**

* **Pool** : The object pool to listen to.

**Output Ports**

* **Result** : The object retrieved from the pool.

**Behavior**

This unit is part of the Object Pool system. When an object is requested from the specified pool, this event fires and outputs the retrieved object. Useful for managing pooled objects and responding immediately when they become available.