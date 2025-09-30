# CreateArray

<img width="366" height="436" alt="image" src="https://github.com/user-attachments/assets/84f1c102-4d65-4747-a60c-d32f23afeaf8" />

The **CreateArray** node generates a new multi-dimensional array at runtime.  
You can specify the number of dimensions and the type of elements the array will hold.

**Input Ports**

* **[Dimension Inputs]** : One input per array dimension specifying the length of that dimension.

**Output Ports**

* **result** : Returns the newly created array, typed according to the `type` property.

**Properties**

* **type** : The type of this array.

* **dimensions** : The amount of dimensions we want this array to have. Max of 32 dimensions.