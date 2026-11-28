# C# Object Oriented Programming

A console project that practices the core ideas of OOP in C#. It was built step by step as one solution, with each class adding a new concept.

## Concepts Covered

- Encapsulation: properties, access modifiers and constructor chaining
- Inheritance and polymorphism: `virtual`, `abstract` and `override`
- Composition: `Picture` holds a collection of shapes
- Operator overloading: `+`, `==` and `!=`
- Type conversion: `implicit` and `explicit` operators

## Classes

| Class | What it shows |
| --- | --- |
| `Point3D` | Constructor chaining, `==` and `!=`, distance calculation |
| `Fraction` | `+` operator, implicit conversion from int, explicit conversion to double |
| `Point2d` | Simple 2D point used by the shapes |
| `Shape` | Abstract base class with `calcArea()` |
| `Line` | Length between two points |
| `Rectangle` | Area from two corner points |
| `Square` | Inherits from `Rectangle` |
| `Circle` | Area from a center and radius |
| `Picture` | Collection of shapes |

## Getting Started

Requires the .NET 8 SDK.

```bash
git clone https://github.com/IbrahimS369/CSharp-OOP.git
cd CSharp-OOP
dotnet run
```

`Program.cs` has the demo code for each class. Uncomment a block to try it.
