# DecayFunction

<img width="240" height="226" alt="Screenshot 2025-09-30 164027" src="https://github.com/user-attachments/assets/374fa7c9-135b-4a05-9857-a927b18b7c9b" />

Takes a given float input (0-1) and scales it across the specified range.

**Input Ports**

* **input** : The (0-1) input to interpolate onto the range between minimum and maximum
* **minimum** : The minimum valid output.  Returned when the input is 0.
* **decayFactor** : The maximum valid output.  Returned when the input is 1.
* **scale** : The maximum valid output.  Returned when the input is 1.

**Output Ports**

* **output** : The result of the interpolation (minimum-maximum).

