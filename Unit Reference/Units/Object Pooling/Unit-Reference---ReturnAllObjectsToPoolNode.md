# ReturnAllObjectsToPoolNode

<img width="194" height="167" alt="image" src="https://github.com/user-attachments/assets/e0274b5e-815c-4181-82c0-4696d4e203ed" />

Returns all objects back to the specified object pool.

**Input Ports**

* **Enter** : Trigger input to return all objects to the pool.
* **Pool** : The object pool from which all objects will be returned. If null, defaults to self.

**Output Ports**

* **Exit** : Trigger output fired after all objects have been returned to the pool.