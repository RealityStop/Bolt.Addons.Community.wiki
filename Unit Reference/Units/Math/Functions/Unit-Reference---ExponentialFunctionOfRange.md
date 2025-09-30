# ExponentialFunctionOfRange

<img width="352" height="279" alt="Screenshot 2025-09-30 164110" src="https://github.com/user-attachments/assets/3b0a09d7-924d-499a-84a9-8fff7a181ce8" />

Takes a given float input (0-1) and scales it across the specified range.

**Input Ports**

* **input** : The (0-1) input to interpolate onto the range between minimum and maximum
* **minimumRange** : The minimum valid output.  Returned when the input is 0.
* **maximumRange** : The minimum valid output.  Returned when the input is 0.
* **minimumValue** : The minimum valid output.  Returned when the input is 0.
* **exponent** : The maximum valid output.  Returned when the input is 1.
* **scale** : The maximum valid output.  Returned when the input is 1.

**Output Ports**

* **output** : The result of the interpolation (minimum-maximum).

