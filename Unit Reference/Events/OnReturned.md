# OnReturned

![UnitImage](Placeholder)

Triggers when an object is returned to a specified object pool.

**Input Ports**

* **Pool** : The object pool to listen to.

**Output Ports**

* **Result** : The object returned to the pool.

**Behavior**

This unit is part of the Object Pool system. When an object is returned to the specified pool, this event fires and outputs the returned object. Useful for managing pooled objects and responding immediately when they are recycled.