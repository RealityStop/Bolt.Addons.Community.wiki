# ReturnAllObjectsToPoolNode

<img width="214" height="168" alt="ReturnAll" src="https://github.com/user-attachments/assets/308bc6a5-cfcf-44d4-ab82-d0714ecea508" />

Returns all objects back to the specified object pool.

**Input Ports**

* **Enter** : Trigger input to return all objects to the pool.
* **Pool** : The object pool from which all objects will be returned. If null, defaults to self.

**Output Ports**

* **Exit** : Trigger output fired after all objects have been returned to the pool.