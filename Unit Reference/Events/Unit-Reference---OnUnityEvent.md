# OnUnityEvent

<img width="469" height="374" alt="Screenshot 2025-09-30 141721" src="https://github.com/user-attachments/assets/4a95415d-82fe-4ad2-9ff5-22b66a501981" />

Triggers whenever a specified UnityEvent is invoked, allowing flow to react dynamically to events defined in the Unity Editor.

**Input Ports**

* **UnityEvent** : The `UnityEvent` to listen to. This can be any UnityEvent or UnityEvent<T> component in your scene.

**Behavior**

This unit dynamically connects to the provided UnityEvent and triggers whenever the event is invoked. It supports up to four generic parameters and will output the event arguments via corresponding output ports (`arg0` to `arg3`). This is useful for bridging UnityEvents with Bolt/Visual Scripting flows, enabling event-driven logic without additional scripting.