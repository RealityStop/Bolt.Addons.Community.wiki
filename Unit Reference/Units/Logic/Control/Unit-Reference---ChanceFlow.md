# ChanceFlow

<img width="261" height="173" alt="ChanceFlow" src="https://github.com/user-attachments/assets/bd2a3070-518a-4cf7-aadf-de0cf09665bc" />

The **ChanceFlow** node triggers one of two outputs based on a given probability.  
This allows you to add randomness or chance-based logic to your graphs.  

The probability value is clamped between 0 and 100%, and a random value is compared against it to determine which output is triggered.

**Input Ports**

* **value** : The probability (0–100) that determines the chance to trigger the `Succeeded` output.
* **enter** : The control flow input that triggers the evaluation.

**Output Ports**

* **Succeeded** : Control flow output triggered if the random check succeeds based on the probability.
* **Failed** : Control flow output triggered if the random check fails.