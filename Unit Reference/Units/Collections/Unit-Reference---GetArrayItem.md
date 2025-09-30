# GetArrayItem

<img width="371" height="442" alt="Screenshot 2025-09-30 164415" src="https://github.com/user-attachments/assets/67c71c5b-9c85-4465-9feb-b998804a3423" />

The **GetArrayItem** node retrieves a value from a multidimensional array based on the specified indices for each dimension.

**Properties**

* **dimensions** : The number of dimensions the array has (maximum of 32).

**Input Ports**

* **array** : The target array to retrieve the value from.
* **[Index Inputs]** : Inputs for each dimension index to specify the item to get.

**Output Ports**

* **value** : The value at the specified indices in the array.