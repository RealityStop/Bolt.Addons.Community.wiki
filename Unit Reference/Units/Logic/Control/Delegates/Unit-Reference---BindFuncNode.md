# Bind Func

<img width="264" height="237" alt="Screenshot 2025-09-30 130348" src="https://github.com/user-attachments/assets/3a936b29-a9e5-4ea1-bcf1-9450fb2f3116" />

The Bind Func binds one `IFunc` delegate to another. This allows you to chain or redirect function delegates, so that invoking **a** will call **b** and return its result.  

**Input Ports**

* **enter** : Control flow entry point. Executes the binding operation.  
* **a** : The target `IFunc` delegate to bind to.  
* **b** : The `IFunc` delegate being bound.

**Output Ports**

* **exit** : Control flow output triggered after the binding is completed.