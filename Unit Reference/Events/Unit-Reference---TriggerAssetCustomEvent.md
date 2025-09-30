# TriggerAssetCustomEvent

<img width="335" height="237" alt="Screenshot 2025-09-30 141548" src="https://github.com/user-attachments/assets/8b5df920-314b-4037-9326-09c209758e39" />

The `TriggerAssetCustomEvent` unit triggers a custom event on a specified `ScriptGraphAsset`. It allows you to pass arguments to the event and control when the event is invoked.

**Input Ports**

* **enter** : The Control Input that triggers the event.
* **asset** : The `ScriptGraphAsset` where the custom event will be triggered.
* **name** : The name of the custom event to trigger.
* **arg 0…arg N** : Optional arguments passed to the custom event, depending on the `Count` setting.

**Output Ports**

* **exit** : The Control Output fired after the event has been triggered.