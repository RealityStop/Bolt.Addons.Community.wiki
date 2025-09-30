# Bind Action

<img width="210" height="192" alt="Screenshot 2025-09-30 130247" src="https://github.com/user-attachments/assets/f7ae7f0b-614a-466c-b90c-08f69cd56de8" />

The Bind Action binds one `IAction` delegate to another, allowing you to chain or redirect delegate calls. When executed, it assigns delegate **b** to delegate **a**, so that invoking **a** will call **b**.  

**Input Ports**

* **enter** : Control flow entry point. Executes the binding operation.  
* **a** : The target `IAction` delegate to bind to.  
* **b** : The `IAction` delegate being bound.

**Output Ports**

* **exit** : Control flow output triggered after the binding is completed.