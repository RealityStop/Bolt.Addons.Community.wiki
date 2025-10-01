# ClassAsset

The **ClassAsset** lets you design fully configurable C# classes directly inside Unity using Visual Scripting.  
You can define fields, properties, methods, constructors, inheritance, and interfaces — without writing C# by hand.  

⚠️ **Important**: You’ll need a basic understanding of C# concepts like methods, fields, and properties.

---

## ✨ Features
- Inherit from existing types.  
- Define **fields** and **properties** with optional FlowGraphs for custom getters/setters.  
- Add **methods** with parameters, return types, and FlowGraph logic.  
- Generate **constructors** with initializers and FlowGraphs.  
- Apply **attributes** to classes, fields, properties, and methods.  

<img width="476" height="794" alt="image" src="https://github.com/user-attachments/assets/ba086d9d-05e9-4bab-989c-af2494e11928" />

---

## 🚀 Getting Started

### 1. Create a ClassAsset
In the Project window:  
`Create → Visual Scripting → Community → Code → Class`

<img width="967" height="621" alt="Screenshot 2025-09-30 201649" src="https://github.com/user-attachments/assets/8e631357-fdc3-4f2a-ab5e-cd83d1e493f5" />

---

### 2. Configure Class Info
- **Title** – Name of the class  
- **Category** – Namespace for the type  
- **Class Modifier** – `None`, `Abstract`, `Partial`, `Sealed`, `Static`, or `Static Partial`  
- **Attributes** – Any class-level attributes  

<img width="475" height="145" alt="image" src="https://github.com/user-attachments/assets/32808568-8847-4bf7-bb34-34700df88567" />

---

### 3. Options
- `Serialized` → Adds `[Serializable]`  
- `Inspectable` → Adds `[Inspectable]`  
- `Include In Settings` → Adds `[IncludeInSettings(true)]`  
- `Flag for Defined Event Filtering` → Marks this class for Defined Event nodes  
- `ScriptableObject` → Makes the class inherit from `ScriptableObject`  
- `Inherits Type` → Enable to inherit from a custom type  
- `Interfaces` → List of interfaces to implement  

<img width="479" height="229" alt="image" src="https://github.com/user-attachments/assets/0cb44348-9fdd-4574-882b-1a883452c694" />

---

### 4. Define Members
You can add **constructors, fields, properties, and methods**.  

#### Constructors
- `Scope`  
- `Initializer` type (`Base` or `This`)  
- `Parameters` (with option to use in initializer)  
- `Body graph`  

<img width="459" height="322" alt="image" src="https://github.com/user-attachments/assets/054f973c-2a03-4292-ba65-7ae42e7ed01a" />

Example:  

<img width="192" height="139" alt="image" src="https://github.com/user-attachments/assets/5a4b9bab-68f7-422b-af81-07667601262a" />

---

#### Fields & Properties
- `Scope`  
- `Modifier`  
- `Name`  
- `Type`  
- `Default value` (optional)  
- `Attributes` (optional)  

<img width="477" height="207" alt="image" src="https://github.com/user-attachments/assets/45001f58-336a-443d-a738-3fc552a6fc13" />

Result:  

<img width="127" height="19" alt="image" src="https://github.com/user-attachments/assets/67047961-56c0-4286-b9c0-66802c4303f9" />

**Property Info**  
- Getter/Setter FlowGraphs (optional)  
- Getter scope  
- Setter scope  

<img width="471" height="286" alt="image" src="https://github.com/user-attachments/assets/2317df21-9ce7-4109-9fc0-f5bb0849d476" />

Result:  

<img width="188" height="24" alt="image" src="https://github.com/user-attachments/assets/14fc1b55-14d5-47b5-8ab5-0ec10882d23c" />

---

#### Methods
- `Scope`  
- `Modifier`  
- `Name`  
- `Return type`  
- `Parameters`  
- `Body graph`  
- `Attributes` (optional)  
- `Generics` (experimental)  

<img width="477" height="246" alt="image" src="https://github.com/user-attachments/assets/965a9661-0052-45cb-9806-c5640074a4b2" />

Result:  

<img width="178" height="48" alt="image" src="https://github.com/user-attachments/assets/13d0ef70-4bde-4245-97a3-b9de79d5b2a2" />

---

### 5. Add Logic
Click **Edit** on a constructor, property, or method to open its FlowGraph and add logic connected to the entry unit.

<img width="933" height="365" alt="image" src="https://github.com/user-attachments/assets/f4d54db7fcbb" />

Result:  

<img width="202" height="96" alt="image" src="https://github.com/user-attachments/assets/c1af92c6-9138-477a-9afc-ab2b5f0cbb2b" />

---

### 6. Compile
Compile via the **C# Preview** or `Addons > Compile Selected`.  
This generates a ready-to-use C# class with all members.

---

## ✅ Final Result (excluding constructors)

<img width="478" height="676" alt="image" src="https://github.com/user-attachments/assets/9d1753de-4b55-4494-981a-b2d6af980fd5" />

<img width="503" height="280" alt="image" src="https://github.com/user-attachments/assets/c2f4d4e3-ad85-4122-8557-0e553a165d03" />

---

## 📚 Advanced Features

### Required Info
When inheriting a type, the **Required Info** section lists all members that must be implemented.

### Overridable Members
Lists methods and properties you can override from the base type.

### Member Units
On your graph, a new **CSharp** section appears in the fuzzy finder, giving you units for:  
- Inherited members  
- Asset members (methods, properties, fields)  
- Asset type (`typeof(CurrentAssetType)`)  