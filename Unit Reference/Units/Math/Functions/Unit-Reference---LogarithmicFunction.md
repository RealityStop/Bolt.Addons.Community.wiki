# LogarithmicFunction

<img width="246" height="249" alt="Screenshot 2025-09-30 164150" src="https://github.com/user-attachments/assets/53163e1b-4a29-40a5-89d6-6741b28ed7da" />

Takes a given float input (0-1) and scales it across the specified range.

**Input Ports**

* **input** : The (0-1) input to interpolate onto the range between minimum and maximum
* **minimum** : The minimum valid output.  Returned when the input is 0.
* **exponent** : The maximum valid output.  Returned when the input is 1.
* **scale** : The maximum valid output.  Returned when the input is 1.

**Output Ports**

* **output** : The result of the interpolation (minimum-maximum).

