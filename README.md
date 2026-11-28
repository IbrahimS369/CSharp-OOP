# C# OOP

A console project where I practiced object oriented programming in C#. I built it step by step, and each class added a new idea.

## What I practiced

- Encapsulation with properties and constructor chaining
- Inheritance and polymorphism using `abstract`, `virtual` and `override`
- Composition, where `Picture` holds a list of shapes
- Operator overloading for `+`, `==` and `!=`
- `implicit` and `explicit` conversions

## Classes

- `Point3D`: a 3D point with `==`, `!=` and a distance method
- `Fraction`: adds fractions, converts from int, and converts to double
- `Point2d`: a simple 2D point
- `Shape`: the abstract base class with `calcArea()`
- `Line`: finds the length between two points
- `Rectangle`: finds the area
- `Square`: inherits from `Rectangle`
- `Circle`: finds the area from a radius
- `Picture`: holds a collection of shapes

## Run it

You need the .NET 8 SDK.

```bash
git clone https://github.com/IbrahimS369/CSharp-OOP.git
cd CSharp-OOP
dotnet run
```

The demo code is in `Program.cs`. Most of it is commented out, so uncomment the part you want to try.
