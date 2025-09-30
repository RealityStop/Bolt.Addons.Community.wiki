# DecayFunctionOfRange

<img width="304" height="266" alt="Screenshot 2025-09-30 164038" src="https://github.com/user-attachments/assets/b9653c61-3d54-4296-9e68-779fcb3277af" />

Takes a given float input (0-1) and scales it across the specified range.

**Input Ports**

* **input** : The (0-1) input to interpolate onto the range between minimum and maximum
* **minimumRange** : The minimum valid output.  Returned when the input is 0.
* **maximumRange** : The minimum valid output.  Returned when the input is 0.
* **minimumValue** : The minimum valid output.  Returned when the input is 0.
* **decayFactor** : The maximum valid output.  Returned when the input is 1.
* **scale** : The maximum valid output.  Returned when the input is 1.

**Output Ports**

* **output** : The result of the interpolation (minimum-maximum).

