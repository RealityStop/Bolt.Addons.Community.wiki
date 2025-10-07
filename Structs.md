# StructAsset

The **StructAsset** lets you visually design C# structs inside Unity using Visual Scripting.  
Structs are lightweight value types ideal for small data containers or configurations.

---

## Features
- Create **value types** (`struct`) with public or private members.  
- Define **fields**, **properties**, **constructors**, and **methods** visually.  
- Add **interfaces** and **custom attributes**.  
- Supports `[Serializable]`, `[Inspectable]`, `[IncludeInSettings]`, and `IDefinedEvent`.  
- Integrates with FlowGraphs to generate logic for methods, getters, setters, and constructors.  

<img width="476" height="495" alt="image" src="https://github.com/user-attachments/assets/6fa19789-c3ca-4a3f-9e9a-98c0edc56c6b" />

---

## Getting Started

### 1. Create a StructAsset
In the Project window:  
`Create → Visual Scripting → Community → Code → Struct`

---

### 2. Struct Info

| Setting | Description |
|----------|--------------|
| **Title** | The name of the struct (e.g., `Vector2D`). |
| **Category** | The namespace where the struct will be placed (e.g., `Game.Math`). |
| **Attributes** | Struct-level attributes like `[Serializable]` or `[IncludeInSettings(true)]`. |
| **Interfaces** | Interfaces that the struct implements (e.g., `IEquatable<T>`). |

<img width="484" height="303" alt="image" src="https://github.com/user-attachments/assets/65ed157c-a557-46b5-a176-0c2bbf0a51d1" />

---

### 3. Options

| Option | Description |
|---------|--------------|
| **Serialized** | Adds `[Serializable]`. |
| **Inspectable** | Adds `[Inspectable]`. |
| **Include In Settings** | Adds `[IncludeInSettings(true)]`. |
| **Flag for Defined Event Filtering** | Implements `IDefinedEvent` for Defined Event filtering. |
| **Interfaces** | Add one or more interfaces to implement. |

---

### 4. Define Members

#### Constructors

| Option | Description |
|---------|--------------|
| **Scope** | Access modifier (e.g., `public`). |
| **Initializer Type** | `None` or `This` (structs cannot call `base()`). |
| **Parameters** | Define constructor parameters. |
| **Body Graph** | Optional FlowGraph for constructor logic. |

<img width="480" height="472" alt="image" src="https://github.com/user-attachments/assets/b5034d4f-feca-4605-8e9b-b29d0a765843" />

<img width="604" height="283" alt="image" src="https://github.com/user-attachments/assets/ea912ef2-cf65-4894-af78-9e709e235c06" />

Example result:  

```csharp
public Vector2D(float x, float y)
{
    X = x;
    Y = y;
}
```

## Fields

Add variables directly to the struct.  
Each field can have:

| Option | Description |
|---------|--------------|
| **Scope** | Access modifier (e.g., `public`, `private`). |
| **Modifier** | Optional modifier like `static`. |
| **Name** | The field or property name. |
| **Type** | The data type. |
| **Default Value** | Optional default initializer. |
| **Attributes** | Optional field or property attributes. |

<img width="481" height="412" alt="image" src="https://github.com/user-attachments/assets/5bfc732c-1dc9-4e49-b69a-3c06e99a2f83" />

**Example result:**

```csharp
public float X;
public float Y;
```

## Properties

Properties can include getter and setter FlowGraphs, letting you define custom logic visually.

Options include:

| Option | Description |
|---------|--------------|
| **Getter / Setter FlowGraphs** | Optional logic for custom get/set. |
| **Getter Scope** | Access level for the getter. |
| **Setter Scope** | Access level for the setter. |

<img width="468" height="238" alt="image" src="https://github.com/user-attachments/assets/4fa333e2-d36c-4519-bdbb-63532281f57d" />

<img width="786" height="532" alt="image" src="https://github.com/user-attachments/assets/bbf0076d-62d0-40fb-b804-47de391a856c" />

Example result:
```csharp
public float Magnitude
{
    get
    {
        return UnityEngine.Mathf.Sqrt(((X * X) + (Y * Y)));
    }
}
```

## Methods

Add custom struct methods with parameters, return types, and logic graphs.

| Option | Description |
|---------|--------------|
| **Scope** | Access modifier. |
| **Modifier** | Optional method modifier. |
| **Name** | The method name. |
| **Return Type** | The return type (e.g., `void`, `int`). |
| **Parameters** | The list of input parameters. |
| **Body Graph** | The FlowGraph used for logic. |
| **Attributes** | Optional method attributes. |

![Method](https://i.imgur.com/wxliAhD.png)

![Method Graph](https://i.imgur.com/U9ZFhzn.png)

Example result:

```csharp
public void Normalize()
{
    float length = Magnitude;
    X = (X / length);
    Y = (Y / length);
}
```

## Required Info
- *Implement any info that the struct requires*

<img width="478" height="90" alt="image" src="https://github.com/user-attachments/assets/8e91aafc-27ec-4156-9f91-9d5fce50f992" />

Graph:

<img width="725" height="512" alt="image" src="https://github.com/user-attachments/assets/1a7d5703-a743-425f-8190-b8f19ea2ebf4" />

Example result:

```csharp
public bool Equals(Vector2D other)
{
    return (X == other.X && Y == other.Y);
}
```

# 5. Compile

Compile your struct using C# Preview or `Addons → Compile Selected`.
This generates a valid .cs file that behaves like a standard Unity struct.

## Final Result

```csharp
#pragma warning disable
using System;
using Unity.VisualScripting;


namespace Game.Math
{
    [Serializable]
    [IncludeInSettings(true)]
    public struct Vector2D : IEquatable<Vector2D>
    {
        public float X;
        public float Y;

        public float Magnitude
        {
            get
            {
                return UnityEngine.Mathf.Sqrt(((X * X) + (Y * Y)));
            }
        }

        public Vector2D(float x, float y)
        {
            X = x;
            Y = y;
        }

        public void Normalize()
        {
            float length = Magnitude;
            X = (X / length);
            Y = (Y / length);
        }

        public bool Equals(Vector2D other)
        {
            
            return (X == other.X && Y == other.Y);
        }
    }
}
```

## Member Units
A new CSharp section appears in the fuzzy finder, giving you units for:

- Asset-defined members (`methods`, `properties`, `fields`)
- The asset type (`typeof(CurrentAssetType)`)

## See Also

- [C# Generation](https://github.com/RealityStop/Bolt.Addons.Community/wiki/C%23-Generation)
- [ClassAsset](https://github.com/RealityStop/Bolt.Addons.Community/wiki/Classes)
- [C# Preview Window](https://github.com/RealityStop/Bolt.Addons.Community/wiki/C%23-Preview)