# LogarithmicFunctionOfRange

<img width="379" height="307" alt="Screenshot 2025-09-30 164208" src="https://github.com/user-attachments/assets/785ad12e-9a16-4cad-8c9c-366d14c58a90" />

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

