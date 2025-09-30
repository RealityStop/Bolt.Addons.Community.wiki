# MathParamNode

<img width="1030" height="418" alt="Screenshot 2025-09-30 163834" src="https://github.com/user-attachments/assets/a7e6162c-96e0-4425-b588-9056347f25e3" />

The **Math Op** node performs arithmetic operations on multiple inputs.  
It can operate on numeric inputs (float) or non-numeric objects using operator utilities.  
The operation type determines how the inputs are combined: add, subtract, multiply, or divide.

**Properties**

* **OperationType** : The arithmetic operation to perform (`Add`, `Subtract`, `Multiply`, `Divide`).
* **nonNumeric** : Determines whether the node should handle non-numeric inputs using operator utilities.
* **argumentCount** : amount of inputs to use.

**Input Ports**

* **arguments** : The inputs to the node. The number of inputs is defined by the node’s **argumentCount** property.

**Output Ports**

* **output** : The result of the arithmetic operation, either as a `float` or `object` depending on **nonNumeric**.