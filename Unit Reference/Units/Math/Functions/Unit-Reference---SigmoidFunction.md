# SigmoidFunction

<img width="317" height="278" alt="Screenshot 2025-09-30 164232" src="https://github.com/user-attachments/assets/84a595ee-d9ab-4436-8e19-c8cf174b0699" />

Takes a given float input (0-1) and scales it across the specified range.

**Input Ports**

* **input** : The (0-1) input to interpolate onto the range between minimum and maximum
* **minimum** : The minimum valid output.  Returned when the input is 0.
* **inflectionPoint** : The maximum valid output.  Returned when the input is 1.
* **scale** : The maximum valid output.  Returned when the input is 1.
* **decayFactor** : The maximum valid output.  Returned when the input is 1.

**Output Ports**

* **output** : The result of the interpolation (minimum-maximum).

