# DefinedEventNode

![UnitImage](Placeholder)

(Previously named **DefinedEvent**)

Listens for an event by type, rather than by name. In other respects, it acts similar to the built-in Custom Unit.

**Output Ports**

* **Value** : Outputs the event data when `IsRestricted` is false.
* **[Field/Property Ports]** : If `IsRestricted` is true, outputs individual fields and properties of the event data as separate ports.