# Unbind Func
![UnitImage](Placeholder)

The Unbind Func removes a previously bound `IFunc` delegate. When executed, it disconnects delegate **b** from delegate **a**, so that invoking **a** will no longer redirect to **b**.  

**Input Ports**

* **enter** : Control flow entry point. Executes the unbinding operation.  
* **a** : The target `IFunc` delegate to unbind from.  
* **b** : The `IFunc` delegate being removed.

**Output Ports**

* **exit** : Control flow output triggered after the unbinding is completed.