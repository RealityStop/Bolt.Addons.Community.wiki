# GlobalDefinedEventNode

<img width="291" height="217" alt="Screenshot 2025-09-30 141402" src="https://github.com/user-attachments/assets/b7c7c748-12c9-4916-a049-531b459a04dd" />

Listens for an event by type, rather than by name. In other respects, it acts similar to the built-in Custom Unit. This variation listens for events triggered by any Trigger Global Defined Event.

**Output Ports**

* Dynamically generated based on the `EventType`.  
  * If **restricted**, each field and property of the event type gets its own output port.  
  * If **not restricted**, a single `Value` output port returns the event data.