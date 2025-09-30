# ConvertNode

<img width="644" height="426" alt="Screenshot 2025-09-30 164519" src="https://github.com/user-attachments/assets/9077d7eb-2cd1-471f-a1b2-070457bbb55c" />

The **Convert** node allows you to transform a value from one type to another at runtime.  
It supports conversion to any specified type, to an array of objects, or to a list of objects.  
This node is particularly useful for working with dynamic data or preparing values for other nodes that expect a specific type.

**Input Ports**

* **value** : The input value to be converted. Can be any object or collection.

**Output Ports**

* **result** : The converted value, whose type depends on the node's conversion mode:
  * `Any` → Converted to the specified `type`.
  * `ToArrayOfObject` → Converted to `object[]`.
  * `ToListOfObject` → Converted to `List<object>`.