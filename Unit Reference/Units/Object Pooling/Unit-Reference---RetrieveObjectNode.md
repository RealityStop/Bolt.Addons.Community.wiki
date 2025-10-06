# RetrieveObjectNode

<img width="209" height="166" alt="RetrieveObject" src="https://github.com/user-attachments/assets/4600f522-36de-4500-a0c9-115fc180ef33" />

Retrieves an object from the specified object pool.

**Input Ports**

* **Enter** : Trigger input to retrieve an object from the pool.
* **Pool** : The object pool from which to retrieve the object. If null, defaults to self.

**Output Ports**

* **Retrieved** : Trigger output fired after the object has been retrieved.
* **Result** : The GameObject retrieved from the pool.