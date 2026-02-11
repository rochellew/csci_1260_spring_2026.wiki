# Lab 02: Not Clue - Interfaces & Inheritance

## Learning Objectives

By the end of this lab, you will be able to:
- Implement and use interfaces in C#
- Apply inheritance to create class hierarchies
- Use auto-implemented properties effectively
- Create UML class diagrams showing relationships
- Understand polymorphism through practical application

## Lab Scenario

You are building a simplified version of a mystery board game (like Clue but...**NOT**...for copyright reasons). Players move around a mansion, collect clues, and try to solve a mystery. The game involves various game pieces (players, rooms, weapons, clues) that share common behaviors through interfaces and inheritance.

> [!Note] 
> 
> Certain milestones will have you answer some questions -- part of your submission will be a report (`Lab2Report.docx` or `Lab2Report.pdf`). Put the answers to these questions under **clearly-labeled** module sections in your report.

## Setup

### Create the Solution Structure

1. **Create a new Console Application**
   - Name: `NotClueGame`
   - This will be your main/driver project

2. **Add a Class Library to the solution**
   - Right-click solution → Add → New Project
   - Choose "Class Library"
   - Name: `NotClue`
   - Delete the default `Class1.cs`

3. **Add Project Reference**
   - Right-click `NotClueGame` project → Add → Project Reference
   - Check the box next to `NotClue`
   - Click OK

4. **Add `using` statements to `Program.cs`** (in `NotClueGame`):
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using NotClue;
```

Your solution structure should look like tis:
```
NotClueGame (Solution)
├── NotClueGame (Console App) - for testing
└── NotClue (Class Library) - your implementations
```

## Milestone 1: Interfaces & Basic Classes

### Hints

> [!Note]  
> **Auto-Implemented Properties** are a shorthand way to declare properties without explicitly defining a *backing field*. The compiler __automatically__  generates the private field for you.
>
> ```csharp
> // Auto-implemented property
> public string Name { get; set; }
> 
> // Equivalent to:
> private string _name;
> public string Name 
> { 
>     get { return _name; } 
>     set { _name = value; } 
> }
> ```

> [!Note]
> **Interfaces** define a contract that classes must fulfill. They specify what methods and properties a class must implement, but not how. Use the `I` prefix for interface names (e.g., `IMovable`, `IPlayable`).

### Tasks

All files in this milestone go in the `NotClue` class library project.

#### **1.1: Create the `IMovable` interface**

Create a new file called `IMovable.cs` in the `NotClue` project.

Your interface must include:
- An `int` property called `X` with `get` and `set` (auto-implemented)
- An `int` property called `Y` with `get` and `set` (auto-implemented)
- A method `Move` that takes two `int` parameters (`deltaX` and `deltaY`) and returns `void`
- A method `GetPosition` that takes no parameters and returns a `string`

#### **1.2: Create the `IDescribable` interface**

Create a new file called `IDescribable.cs` in the `NotClue` project.

Your interface must include:
- A `string` property called `Name` with `get` and `set` (auto-implemeted)
- A method `GetDescription` that takes no parameters and returns a `string`

#### **1.3: Create the `Player` class**

Create a new file called `Player.cs` in the `NotClue` project.

Your class must:
- Implement both `IMovable` and `IDescribable` interfaces
- Have an additional auto-implemented property `Color` of type `string`
- Have a constructor that takes two parameters: `name` (`string`) and `color` (`string`)
  - Set `Name` and `Color` from parameters
  - Initialize `X` and `Y` to 0
- Implement `Move`:
  - Add `deltaX` to `X`
  - Add `deltaY` to `Y`
  - Print: "{Name} moved to ({X}, {Y})"
- Implement `GetPosition`:
  - Return a string in format: "({X}, {Y})"
- Implement `GetDescription`:
  - Return a string in format: "{Name} (Color: {Color}) at position {GetPosition()}"

#### **1.4: Test your code**

In `NotClueGame/Program.cs`, replace the `Main` method with:

```csharp
static void Main(string[] args)
{
    Console.WriteLine("=== MILESTONE 1: Testing Player ===\n");
    
    Player scarlet = new Player("Miss Scarlet", "Red");
    Player mustard = new Player("Colonel Mustard", "Yellow");
    
    Console.WriteLine(scarlet.GetDescription());
    scarlet.Move(3, 4);
    Console.WriteLine(scarlet.GetDescription());
    
    Console.WriteLine();
    
    Console.WriteLine(mustard.GetDescription());
    mustard.Move(2, 1);
    Console.WriteLine(mustard.GetDescription());
}
```

### Expected Output
```
=== MILESTONE 1: Testing Player ===

Miss Scarlet (Color: Red) at position (0, 0)
Miss Scarlet moved to (3, 4)
Miss Scarlet (Color: Red) at position (3, 4)

Colonel Mustard (Color: Yellow) at position (0, 0)
Colonel Mustard moved to (2, 1)
Colonel Mustard (Color: Yellow) at position (2, 1)
```

### Milestone Questions
- What are the two interfaces that `Player` implements?
- What would happen if `Player` didn't implement all the interface members?
- Why use auto-implemented properties instead of fields?