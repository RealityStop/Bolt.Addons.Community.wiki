# DefinedEventNode

<img width="252" height="204" alt="Screenshot 2025-09-30 141338" src="https://github.com/user-attachments/assets/c49d922f-0e14-4b53-a68e-45fa9f68db20" />

Listens for an event by type, rather than by name. In other respects, it acts similar to the built-in Custom Event.

**Output Ports**

* **Value** : Outputs the event data when `IsRestricted` is false.
* **[Field/Property Ports]** : If `IsRestricted` is true, outputs individual fields and properties of the event data as separate ports.