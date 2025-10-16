# ReturnObjectNode

<img width="212" height="183" alt="image" src="https://github.com/user-attachments/assets/fdd3aa3d-758b-46be-a852-b76c632c8403" />

Returns a specific object back to the specified object pool.

**Input Ports**

* **Enter** : Trigger input to return the object to the pool.
* **Pool** : The object pool to which the object will be returned. If null, defaults to self.
* **ObjectToReturn** : The GameObject that will be returned to the pool.

**Output Ports**

* **Exit** : Trigger output fired after the object has been returned to the pool.