# LogNode

![UnitImage](Placeholder)

The **Log** node allows you to output messages to the Unity Console.  
It supports multiple arguments, which can be formatted into a string using the **format** input. You can also choose the type of log: normal, warning, or error.

**Properties**

* **argumentCount** : The number of arguments this node accepts (up to 10).
* **type** : The type of log to output (`Log`, `Warning`, or `Error`).

**Input Ports**

* **format** : The format string used to compose the message with the provided arguments.
* **input** : The control flow input that triggers the log.

* **Arg_0 ... Arg_9** : Optional arguments used in the formatted log message (generated based on **argumentCount**).

**Output Ports**

* **output** : Triggered after the log has been output to the console.