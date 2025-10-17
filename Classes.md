# ClassAsset

The **ClassAsset** lets you design C# classes directly inside Unity using Visual Scripting.  
You can define fields, properties, methods, constructors, inheritance, and interfaces all visually, without writing code.

---

## Features
- Inherit from existing classes or interfaces  
- Define **fields** and **properties**  
- Add **methods** and **constructors**  
- Apply **attributes** to classes and members  
- Generate complete C# classes ready for compilation  

<img width="476" height="794" alt="image" src="https://github.com/user-attachments/assets/ba086d9d-05e9-4bab-989c-af2494e11928" />

---

## Getting Started

### 1. Create a ClassAsset
In the Project window:  
`Create → Visual Scripting → Community → Code → Class`

<img width="967" height="621" alt="Screenshot 2025-09-30 201649" src="https://github.com/user-attachments/assets/8e631357-fdc3-4f2a-ab5e-cd83d1e493f5" />

---

### 2. Class Info

| Setting | Description |
|----------|--------------|
| **Title** | The name of the class. |
| **Category** | The namespace where the class will be placed. |
| **Class Modifier** | `None`, `Abstract`, `Partial`, `Sealed`, `Static`, or `Static Partial`. |
| **Attributes** | Class-level attributes (e.g., `[Serializable]`). |

<img width="475" height="145" alt="image" src="https://github.com/user-attachments/assets/32808568-8847-4bf7-bb34-34700df88567" />

---

### 3. Options

| Option | Description |
|---------|--------------|
| **Serialized** | Adds `[Serializable]`. |
| **Inspectable** | Adds `[Inspectable]`. |
| **Include In Settings** | Adds `[IncludeInSettings(true)]`. |
| **Flag for Defined Event Filtering** | Marks this class for Defined Event nodes. |
| **ScriptableObject** | Makes the class inherit from `ScriptableObject`. |
| **Inherits Type** | Allows the class to inherit from another type. *Unless ScriptableObject is enabled.* |
| **Interfaces** | Adds a list of interfaces to implement. |

<img width="479" height="229" alt="image" src="https://github.com/user-attachments/assets/0cb44348-9fdd-4574-882b-1a883452c694" />

---

## Members

You can add **constructors, fields, properties,** and **methods**.

---

### Constructors

| Option | Description |
|---------|--------------|
| **Scope** | Access modifier (e.g., `public`). |
| **Initializer Type** | Choose between `None`, `Base` or `This`. |
| **Parameters** | Defines constructor parameters. |
| **Body Graph** | Adds logic via FlowGraph. |

<img width="459" height="322" alt="image" src="https://github.com/user-attachments/assets/054f973c-2a03-4292-ba65-7ae42e7ed01a" />

Example:  
<img width="192" height="139" alt="image" src="https://github.com/user-attachments/assets/5a4b9bab-68f7-422b-af81-07667601262a" />

---

### Fields & Properties

| Option | Description |
|---------|--------------|
| **Scope** | Access modifier (e.g., `public`, `private`). |
| **Modifier** | Optional modifier like `static`. |
| **Name** | The field or property name. |
| **Type** | The data type. |
| **Default Value** | Optional default initializer. |
| **Attributes** | Optional field or property attributes. |

<img width="477" height="207" alt="image" src="https://github.com/user-attachments/assets/45001f58-336a-443d-a738-3fc552a6fc13" />

Result:  
<img width="127" height="19" alt="image" src="https://github.com/user-attachments/assets/67047961-56c0-4286-b9c0-66802c4303f9" />

#### Property Info
| Option | Description |
|---------|--------------|
| **Getter / Setter FlowGraphs** | Optional logic for custom get/set. |
| **Getter Scope** | Access level for the getter. |
| **Setter Scope** | Access level for the setter. |

<img width="471" height="286" alt="image" src="https://github.com/user-attachments/assets/2317df21-9ce7-4109-9fc0-f5bb0849d476" />

Result:  
<img width="188" height="24" alt="image" src="https://github.com/user-attachments/assets/14fc1b55-14d5-47b5-8ab5-0ec10882d23c" />

---

### Methods

| Option | Description |
|---------|--------------|
| **Scope** | Access modifier. |
| **Modifier** | Optional method modifier. |
| **Name** | The method name. |
| **Return Type** | The return type (e.g., `void`, `int`). |
| **Parameters** | The list of input parameters. |
| **Body Graph** | The FlowGraph used for logic. |
| **Attributes** | Optional method attributes. |
| **Generics** | (Experimental) Define generic type parameters. |

<img width="477" height="246" alt="image" src="https://github.com/user-attachments/assets/965a9661-0052-45cb-9806-c5640074a4b2" />

Result:  
<img width="178" height="48" alt="image" src="https://github.com/user-attachments/assets/13d0ef70-4bde-4245-97a3-b9de79d5b2a2" />

---

## Logic Graphs

You can edit the logic of constructors, properties, and methods directly through their **FlowGraphs**.

<img width="964" height="305" alt="image" src="https://github.com/user-attachments/assets/b0f6afc8-c8b1-4c18-9d18-e3092cd7ae6f" />

Result:  

<img width="202" height="96" alt="image" src="https://github.com/user-attachments/assets/c1af92c6-9138-477a-9afc-ab2b5f0cbb2b" />

---

## Compilation

Compile your ClassAsset via the **C# Preview** window or  
`Addons → Compile Selected`.  
This generates a ready-to-use C# class file.

---

## ✅ Example Result

<img width="478" height="676" alt="image" src="https://github.com/user-attachments/assets/9d1753de-4b55-4494-981a-b2d6af980fd5" />

<img width="503" height="280" alt="image" src="https://github.com/user-attachments/assets/c2f4d4e3-ad85-4122-8557-0e553a165d03" />

---

## 📚 Advanced Features

### Required Info
When inheriting a type, the **Required Info** section lists all members that must be implemented.

### Overridable Members
Lists all properties and methods that can be overridden from the base type.

### Member Units
A new **CSharp** section appears in the fuzzy finder, giving you units for:  
- Inherited members  
- Asset-defined members (`methods`, `properties`, `fields`)  
- The asset type (`typeof(CurrentAssetType)`)

## See Also

- [C# Generation](https://github.com/RealityStop/Bolt.Addons.Community/wiki/C%23-Generation)
- [StructAsset](https://github.com/RealityStop/Bolt.Addons.Community/wiki/Structs)
- [C# Preview Window](https://github.com/RealityStop/Bolt.Addons.Community/wiki/C%23-Preview)