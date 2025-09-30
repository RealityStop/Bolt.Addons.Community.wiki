# Create Func

<img width="291" height="224" alt="Screenshot 2025-09-30 130332" src="https://github.com/user-attachments/assets/d2c432c9-6f95-445f-90dd-b347455964b0" />

The Create Func creates and exposes an `IFunc` delegate. It works like ActionNode but includes a return value. When invoked, it executes the connected control flow from the **invoke** port and returns a value through the delegate.  

**Input Ports**

* **return** : The value to be returned when the delegate is invoked.

**Output Ports**

* **invoke** : Control flow output that is executed when the delegate is invoked.  
* **Callback** : (Optional) The actual delegate that can be used outside of the `IFunc`. 
* **delegate** : The `IFunc` delegate instance.  
* **parameters** : Outputs corresponding to the parameters of the `IFunc` delegate.
