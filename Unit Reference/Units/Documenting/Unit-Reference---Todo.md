# Todo

<img width="231" height="184" alt="Screenshot 2025-09-30 164927" src="https://github.com/user-attachments/assets/02db5aa5-d57b-490f-a261-5f71ea605119" />

A documentation or reminder unit used to mark unfinished work or tasks within a flow. Optionally logs a warning or throws an error when triggered.

**Input Ports**

* **enter** : The control input that triggers this unit.

**Output Ports**

* **exit** : The control output invoked after the unit executes.

**Properties**

* **ErrorIfHit** : If enabled, throws an exception when the unit is executed.
* **CustomMessage** : Optional message displayed in the console when the unit is triggered.