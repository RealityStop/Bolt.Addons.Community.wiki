# SigmoidFunctionOfRange

<img width="320" height="323" alt="Screenshot 2025-09-30 164243" src="https://github.com/user-attachments/assets/6d58aec6-e7cb-4939-8f71-e580fd8503de" />

Takes a given float input (0-1) and scales it across the specified range.

**Input Ports**

* **input** : The (0-1) input to interpolate onto the range between minimum and maximum
* **minimum** : The minimum valid output.  Returned when the input is 0.
* **minimumRange** : The minimum valid output.  Returned when the input is 0.
* **maximumRange** : The minimum valid output.  Returned when the input is 0.
* **inflectionPoint** : The maximum valid output.  Returned when the input is 1.
* **scale** : The maximum valid output.  Returned when the input is 1.
* **decayFactor** : The maximum valid output.  Returned when the input is 1.

**Output Ports**

* **output** : The result of the interpolation (minimum-maximum).

