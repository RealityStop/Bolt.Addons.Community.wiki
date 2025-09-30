# LinearFunction

<img width="243" height="231" alt="Screenshot 2025-09-30 164120" src="https://github.com/user-attachments/assets/c1aed1fc-4456-47bb-aac7-8639d702fba8" />

Takes a given float input (0-1) and scales it across the specified range.

**Input Ports**

* **input** : The (0-1) input to interpolate onto the range between minimum and maximum
* **minimum** : The minimum valid output.  Returned when the input is 0.
* **maximum** : The maximum valid output.  Returned when the input is 1.

**Output Ports**

* **output** : The result of the interpolation (minimum-maximum).

