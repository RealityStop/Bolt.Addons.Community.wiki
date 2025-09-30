# RandomElementNode

<img width="288" height="223" alt="Screenshot 2025-09-30 164315" src="https://github.com/user-attachments/assets/fa1340c4-89f8-4204-ba7f-037fc443a5ae" />

The **RandomElementNode** selects a random element from a collection or dictionary. It supports both lists and dictionaries, returning either a single random value or, for dictionaries, the corresponding key-value pair.

**Input Ports**

* **enter** : The Control Input triggered when you want to select a random element.  
* **collection** : The collection or list to query, e.g., `IEnumerable` or `IDictionary`.  

**Output Ports**

* **exit** : The Control Output triggered when the random selection is complete.  
* **value** : The randomly selected value from the collection.  
* **key** : _(Optional)_ The randomly selected key from a dictionary if the node is configured as `Dictionary`.