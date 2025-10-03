# Editor Window View

The **Editor Window View** allows you to build Unity Editor windows using Visual Scripting graphs.  
This means you can design and control your own tools without coding.

---

## Features

* Create custom Unity editor windows visually.  
* Add UI elements such as buttons, labels, fields, and containers.  
* Bind logic to UI events directly in your graph.  
* Reuse graphs across multiple editor windows.

---

## How to Use

1. Open a new **Editor Window View** in `Window > Community Addons > New Editor Window View`.  

<img width="552" height="275" alt="Window" src="https://github.com/user-attachments/assets/7749561c-f470-4351-946c-5b39a4cadbc3" />

2. To create a Editor Window Asset go to the Project Tab then right click and go to `Create > Visual Scripting > Community > Editor`.  

<img width="994" height="641" alt="Project Tab" src="https://github.com/user-attachments/assets/25405a3f-b83a-4de4-ba39-7b625678c678" />

3. You can create window variables to store data. After creating the variable you can find it in `Community > Editor > "Your Window Name"` in the Fuzzy Finder.

<img width="245" height="317" alt="image" src="https://github.com/user-attachments/assets/ccbc7695-6c93-4b7a-b882-92a54bd8d9e4" />

4. You can find the window events in `Events > Community > Editor > Window` in the fuzzy finder.

5. Design your UI using the available nodes (e.g., layout, controls, etc). You can add `Bolt.Addons.Community.Editor` to the `Node Library` then Add `HUMEditor` in the `Type Options` for extra Utilities like used in this screenshot:

<img width="1213" height="704" alt="image" src="https://github.com/user-attachments/assets/9c2ef874-097c-4c80-b576-035a71242558" />

But for basic UI all you need is `GUILayout`, you will most likely need to add `GUIContent` to the type options.

6. Chose your Asset in the Reference Picker at the top of the Editor Window View and your graph becomes a fully functional editor window. That updates in Realtime.

<img width="1442" height="419" alt="image" src="https://github.com/user-attachments/assets/5ed706a2-15b3-43bc-9570-70713abb7bd3" />

---