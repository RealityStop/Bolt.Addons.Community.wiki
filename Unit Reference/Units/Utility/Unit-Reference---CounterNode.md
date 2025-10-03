# CounterNode

<img width="260" height="181" alt="Counter" src="https://github.com/user-attachments/assets/82f26420-8d3e-4998-9613-93ab998079f2" />

The **Counter** node tracks how many times it has been triggered.  
It increments a counter each time the `enter` input is fired and allows resetting the counter via the `reset` input.

**Input Ports**

* **enter** : Triggers the counter to increment by 1.
* **reset** : Resets the counter back to 0.

**Output Ports**

* **exit** : Fired after the counter increments or is reset.
* **timesTriggered** : The current value of the counter, representing how many times `enter` has been triggered.