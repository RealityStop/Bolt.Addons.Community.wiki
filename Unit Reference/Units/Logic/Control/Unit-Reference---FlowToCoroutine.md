# FlowToCoroutine

<img width="270" height="235" alt="Screenshot 2025-09-30 130622" src="https://github.com/user-attachments/assets/9cc4b24f-9e24-4a47-8bcc-fce95a70d9e7" />

The **FlowToCoroutine** node converts a standard control flow into a coroutine flow, allowing asynchronous execution. If used inside an existing coroutine flow, it logs a warning since the conversion is unnecessary.

**Input Ports**

* **In** : The control flow input to convert.

**Output Ports**

* **Converted** : Triggered if the flow has been converted into a coroutine.
* **normalFlow** : Continues the normal flow execution without conversion.