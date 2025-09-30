# NegativeValueNode

<img width="299" height="538" alt="Screenshot 2025-09-30 164010" src="https://github.com/user-attachments/assets/fc467fc5-5eab-4073-893e-1827f4bd12d5" />

The **Negate** node outputs the negative of the input value.  
It supports multiple data types, including floats, integers, Vector2, and Vector3.

**Properties**

* **type** : Specifies the type of input to negate. Options include Float, Int, Vector2, and Vector3.

**Input Ports**

* **Float** : The float value to negate (only active if `type` is Float).  
* **Int** : The integer value to negate (only active if `type` is Int).  
* **Vector2** : The Vector2 value to negate (only active if `type` is Vector2).  
* **Vector3** : The Vector3 value to negate (only active if `type` is Vector3).  

**Output Ports**

* **output** : The negated value of the selected input type.