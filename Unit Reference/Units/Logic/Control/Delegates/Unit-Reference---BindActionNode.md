# Bind Action
![UnitImage](Placeholder)

The Bind Action binds one `IAction` delegate to another, allowing you to chain or redirect delegate calls. When executed, it assigns delegate **b** to delegate **a**, so that invoking **a** will call **b**.  

**Input Ports**

* **enter** : Control flow entry point. Executes the binding operation.  
* **a** : The target `IAction` delegate to bind to.  
* **b** : The `IAction` delegate being bound.

**Output Ports**

* **exit** : Control flow output triggered after the binding is completed.