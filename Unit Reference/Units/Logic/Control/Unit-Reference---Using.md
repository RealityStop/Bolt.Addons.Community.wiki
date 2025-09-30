# Using

<img width="211" height="218" alt="Screenshot 2025-09-30 130706" src="https://github.com/user-attachments/assets/170e2cd0-937a-46ca-af38-76508633982b" />

Executes a `using` block for an `IDisposable` object, ensuring proper disposal after execution.

**Input Ports**

* **enter** : Trigger to start the `using` block.
* **value** : The `IDisposable` object to be used and disposed.

**Output Ports**

* **exit** : Invoked after the `using` block completes and the object is disposed.
* **body** : The execution path inside the `using` block.