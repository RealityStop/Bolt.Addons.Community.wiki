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

![Open Window](https://i.imgur.com/EmZmych.png)

2. To create a Editor Window Asset go to the Project Tab then right click and go to `Create > Visual Scripting > Community > Editor`.  

![Create Window Asset](https://i.imgur.com/cfae0b3.png)

3. You can create window variables to store data. After creating the variable you can find it in `Community > Editor > "Your Window Name"` in the Fuzzy Finder.

![Create Window Variable](https://i.imgur.com/OpNJRI1.png)

4. You can find the window events in `Events > Community > Editor > Window` in the fuzzy finder.

5. Design your UI using the available nodes (e.g., layout, controls, etc). You can add `Bolt.Addons.Community.Editor` to the `Node Library` then Add `HUMEditor` in the `Type Options` for extra Utilities like used in this screenshot:

![Graph](https://i.imgur.com/vhqpQjL.png)

But for basic UI all you need is `GUILayout`, you will most likely need to add `GUIContent` to the type options.

6. Chose your Asset in the Reference Picker at the top of the Editor Window View and your graph becomes a fully functional editor window. That updates in Realtime.

![Result](https://i.imgur.com/RSmeGgj.png)

---