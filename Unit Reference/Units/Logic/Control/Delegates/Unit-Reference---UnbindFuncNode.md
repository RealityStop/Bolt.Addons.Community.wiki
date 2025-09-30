# Unbind Func

<img width="260" height="224" alt="Screenshot 2025-09-30 130406" src="https://github.com/user-attachments/assets/c682c1f8-ded5-44ed-8899-f2004657b3a2" />

The Unbind Func removes a previously bound `IFunc` delegate. When executed, it disconnects delegate **b** from delegate **a**, so that invoking **a** will no longer redirect to **b**.  

**Input Ports**

* **enter** : Control flow entry point. Executes the unbinding operation.  
* **a** : The target `IFunc` delegate to unbind from.  
* **b** : The `IFunc` delegate being removed.

**Output Ports**

* **exit** : Control flow output triggered after the unbinding is completed.