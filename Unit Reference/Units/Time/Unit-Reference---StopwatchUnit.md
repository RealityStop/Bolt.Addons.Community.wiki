# StopwatchUnit

<img width="559" height="441" alt="Screenshot 2025-09-30 165141" src="https://github.com/user-attachments/assets/ceec9b03-33a5-4451-99ad-5da68aa03de3" />

Measures elapsed time using a `Stopwatch`. You can start and stop the stopwatch and retrieve elapsed time in various units.

**Input Ports**

* **Start** : Starts the stopwatch.
* **Stop** : Stops the stopwatch.

**Output Ports**

* **Started** : Invoked immediately after the stopwatch is started.
* **Stopped** : Invoked immediately after the stopwatch is stopped.
* **ElapsedSeconds** : Returns the elapsed time in seconds.
* **ElapsedMilliseconds** : Returns the elapsed time in milliseconds.
* **ElapsedMinutes** : Returns the elapsed time in minutes.
* **ElapsedHours** : Returns the elapsed time in hours.
* **IsRunning** : Returns `true` if the stopwatch is currently running, otherwise `false`.