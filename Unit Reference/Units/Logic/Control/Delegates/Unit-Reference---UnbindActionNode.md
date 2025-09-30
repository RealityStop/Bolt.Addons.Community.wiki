# Unbind Action

<img width="247" height="216" alt="Screenshot 2025-09-30 130304" src="https://github.com/user-attachments/assets/fa4673bf-5133-475f-b13b-4b827fd16f41" />

The Unbind Action removes a previously bound `IAction` delegate. When executed, it disconnects delegate **b** from delegate **a**, so that invoking **a** will no longer call **b**.  

**Input Ports**

* **enter** : Control flow entry point. Executes the unbinding operation.  
* **a** : The target `IAction` delegate to unbind from.  
* **b** : The `IAction` delegate being removed.

**Output Ports**

* **exit** : Control flow output triggered after the unbinding is completed.