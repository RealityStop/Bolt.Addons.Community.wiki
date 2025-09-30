# ExponentialFunction

<img width="192" height="190" alt="Screenshot 2025-09-30 164055" src="https://github.com/user-attachments/assets/e9c48bf1-690e-4812-bc3c-0525d92ea65d" />

Takes a given float input (0-1) and scales it across the specified range.

**Input Ports**

* **input** : The (0-1) input to interpolate onto the range between minimum and maximum
* **minimum** : The minimum valid output.  Returned when the input is 0.
* **exponent** : The maximum valid output.  Returned when the input is 1.
* **scale** : The maximum valid output.  Returned when the input is 1.

**Output Ports**

* **output** : The result of the interpolation (minimum-maximum).

