# ClassAsset

The **ClassAsset** is a Visual Scripting asset that allows you to create fully configurable C# classes directly within Unity.  
It provides support for defining fields, properties, methods, constructors, inheritance, interfaces.

*Note: This is not a tutorial on C#, You will be expected to know the basic syntax that exists in the language. Like Methods, Fields, Properties, Parameters, etc*

---

## Features

* Inherit from existing types.
* Define class **fields** and **properties** with getters/setters using FlowGraphs to implement your Get/Set logic with units.
* Add **methods** with parameters, return types, and a FlowGraph for you to implement your method logic with units.
* Generate **constructors** with initializers and a FlowGraph for your to implement your constructor logic with units.
* Apply **attributes** to the class, fields, properties, and methods.

<img width="476" height="794" alt="image" src="https://github.com/user-attachments/assets/ba086d9d-05e9-4bab-989c-af2494e11928" />

---

## Getting Started

**1. Create a new **ClassAsset** in the Project tab:**
`
Create → Visual Scripting → Community → Code → Class
`
<img width="967" height="621" alt="Screenshot 2025-09-30 201649" src="https://github.com/user-attachments/assets/8e631357-fdc3-4f2a-ab5e-cd83d1e493f5" />

---

**2. Input your Class information:**

* **Title** : Name of the class.
* **Category** : The namespace for the type.
* **Class Modifier** : Modifier for the class (None, Abstract, Partial, Sealed, Static, Static Partial).
* **Attributes** : Any attributes you want the class to define.

<img width="475" height="145" alt="image" src="https://github.com/user-attachments/assets/32808568-8847-4bf7-bb34-34700df88567" />

---

**3. Options**
* **Serialized** : Shortcut to add the `[Serializable]` attribute to the class.
* **Inspectable** : Shortcut to add the `[Inspectable]` attribute to the class.
* **Include In Settings** : Shortcut to add the `[IncludeInSettings(true)]` attribute to the class.
* **Flag for Defined Event Filitering** : Used to mark this class as a Defined Event that can be used with the Defined Event nodes.
* **ScriptableObject** : Shortcut for Inheriting from Scriptable Object.
* **Inherits Type** : Turn on to allow the class to inherit a Custom Type.
* **Interfaces** : List of interfaces the class should implement.

<img width="479" height="229" alt="image" src="https://github.com/user-attachments/assets/0cb44348-9fdd-4574-882b-1a883452c694" />

---

3. Add **fields, properties, methods, and constructors**:

* **Constructors**:
  * Scope
  * Initializer Type (optional) (Base, This)
  * Parameters (Optional bool to use the parameter in the Initializer)
  * Body graph

<img width="459" height="322" alt="image" src="https://github.com/user-attachments/assets/054f973c-2a03-4292-ba65-7ae42e7ed01a" />

Examples:

<img width="192" height="139" alt="image" src="https://github.com/user-attachments/assets/5a4b9bab-68f7-422b-af81-07667601262a" />

---

* **Fields/Properties**:
  * Scope
  * Field/Property Modifier
  * Name
  * Type
  * Default value (optional)
  * Attributes (optional)

<img width="477" height="207" alt="image" src="https://github.com/user-attachments/assets/45001f58-336a-443d-a738-3fc552a6fc13" />

Result:

<img width="127" height="19" alt="image" src="https://github.com/user-attachments/assets/67047961-56c0-4286-b9c0-66802c4303f9" />

* **Property Info**
  * Getter/Setter graphs (optional)
  * Getter Scope
  * Setter Scope

<img width="471" height="286" alt="image" src="https://github.com/user-attachments/assets/2317df21-9ce7-4109-9fc0-f5bb0849d476" />

Result:

<img width="188" height="24" alt="image" src="https://github.com/user-attachments/assets/14fc1b55-14d5-47b5-8ab5-0ec10882d23c" />

---

* **Methods**:
  * Scope
  * Modifier
  * Name
  * Return type
  * Parameters
  * Body graph
  * Attributes (optional)
  * Generics (Experimental, might cause problems when used in graphs)

<img width="477" height="246" alt="image" src="https://github.com/user-attachments/assets/965a9661-0052-45cb-9806-c5640074a4b2" />

Result:

<img width="178" height="48" alt="image" src="https://github.com/user-attachments/assets/13d0ef70-4bde-4245-97a3-b9de79d5b2a2" />

---

**4. Add logic**

On your Constructor/Property/Method graph you can click `Edit` and it will open the FlowGraph in here you can add your logic and connect it to the entry Unit.

<img width="933" height="365" alt="image" src="https://github.com/user-attachments/assets/3f30d785-9a5f-463a-9915-f4d54db7fcbb" />

Result:

<img width="202" height="96" alt="image" src="https://github.com/user-attachments/assets/c1af92c6-9138-477a-9afc-ab2b5f0cbb2b" />


---

**5. Compile**

Once you are done you can compile your class in the C# Preview or in `Addons > Compile Selected`. It will automatically generate the C# class with all configured members.

---

## Final Result (Excluding Constructors)

<img width="478" height="676" alt="image" src="https://github.com/user-attachments/assets/9d1753de-4b55-4494-981a-b2d6af980fd5" />

<img width="503" height="280" alt="image" src="https://github.com/user-attachments/assets/c2f4d4e3-ad85-4122-8557-0e553a165d03" />

---

## Extra info

**1. Required Info**

When inheriting a type the Required Info section will appear in here it will show all the Methods, Properties, Constructors that the class is required to implement to avoid throwing errors.

**2. Overridable Members**

This will show a list of Methods or Properties that can use override.

**3. Member Units**

When in a class on the Graph in the fuzzy finder a new Section will popup called CSharp in here you will find Units for using Inherited Members, Asset Members(using the Methods, Properties or Field on the current asset) or the Asset Type Unit which will allow you generate typeof(CurrentAssetType).