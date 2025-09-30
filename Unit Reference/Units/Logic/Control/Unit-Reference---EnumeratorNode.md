# EnumeratorNode

<img width="711" height="411" alt="Screenshot 2025-09-30 165123" src="https://github.com/user-attachments/assets/ee8a0b18-6592-43c8-95cc-68e3f24bf3d0" />

The **Enumerator** node provides a coroutine-style output that can be used to delay execution or iterate over time in a flow graph.

**Output Ports**

* **trigger** : Control flow output that signals the start of the coroutine.
* **enumerator** : Provides an `IEnumerator` to be used for coroutine-based operations.