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

## Milestone 2: Inheritance with Abstract Classes (20 minutes)

### Hints

> [!Note]  
> **Inheritance** allows a class to inherit members from a parent class. The child class gets all public and protected members from the parent. Use the `:` symbol to indicate inheritance: `class Child : Parent`.

> [!Warning]  
> C# only supports **single inheritance** - a class can only inherit from one parent class. However, a class can implement multiple interfaces.

> [!Note] 
> **Abstract classes** cannot be instantiated directly. They can contain abstract methods (no implementation) that must be overridden by child classes, as well as concrete methods (with implementation) that children inherit.

### Tasks

All files go in the **NotClue** class library project.

#### **2.1: Create the `GamePiece` abstract base class**

Create a new file called `GamePiece.cs`.

Your **abstract** class must:
- Implement both `IMovable` and `IDescribable` interfaces
- Have auto-implemented properties for `Name`, `X`, and `Y`
- Have a `protected` constructor that takes three parameters:
  - `name` (`tring`)
  - `startX` (`int`)
  - `startY` (`int`)
  - Set the properties from these parameters
- Implement `Move` (concrete method):
  - Add `deltaX` to `X`
  - Add `deltaY` to `Y`
- Implement `GetPosition` (concrete method):
  - Return string in format: "({X}, {Y})"
- Declare `GetDescription` as an **abstract** method
  - **Must** be overridden by child classes

#### **2.2: Create the `Weapon` class**

Create a new file called `Weapon.cs`.

Your class must:
- Inherit from `GamePiece`
- Have an auto-implemented property `Type` of type `string`
- Have an auto-implemented property `IsCollected` of type `bool`
- Have a constructor with four parameters:
  - `name` (`string`)
  - `type` (`string`)
  - `startX` (`int`)
  - `startY` (`int`)
  - Call the base constructor with `name`, `startX`, `startY`
  - Set `Type` from the parameter
  - Initialize `IsCollected` to `false`
- Override `GetDescription`:
  - If `IsCollected` is true, return: "{Name} ({Type}) - Collected at {GetPosition()}"
  - If `IsCollected` is false, return: "{Name} ({Type}) - Available at {GetPosition()}"
- Add a method `Collect` that returns `void`:
  - Set `IsCollected` to `true`
  - Print: "{Name} has been collected!"

#### **2.3: Create the `Clue` class**

Create a new file called `Clue.cs`.

Your class must:
- Inherit from `GamePiece`
- Have auto-implemented properties:
  - `Category` (`string`)
  - `Information` (`string`)`
  - `IsDiscovered` (`bool`)
- Have a constructor with five parameters:
  - `name` (`string`)
  - `category` (`string`)
  - `information` (`string`)
  - `startX` (`int`)
  - `startY` (`int`)
  - Call `base` constructor appropriately
  - Set `Category` and `Information` from parameters
  - Initialize `IsDiscovered` to `false`
- Override `GetDescription`:
  - If `IsDiscovered` is true, return: "Clue: {Name} ({Category}) - \"{Information}\" at {GetPosition()}"
  - If `IsDiscovered` is false, return: "Clue: {Name} ({Category}) - Not yet discovered at {GetPosition()}"
- Add a method `Discover` that returns `void`:
  - Set `IsDiscovered` to `true`
  - Print a blank line
  - Print: "Clue discovered: {Information}"

#### **2.4: Test your inheritance**

Update `Main()` in `NotClueGame/Program.cs`:

> [!Note]
>
> You can  add this code after the existing code in `Main`. Either comment out what is there already, or just leave it in. 

```csharp
static void Main(string[] args)
{
    Console.WriteLine("=== MILESTONE 2: Testing Inheritance ===\n");

    Weapon candlestick = new Weapon("Candlestick", "Melee", 5, 5);
    Weapon revolver = new Weapon("Revolver", "Ranged", 8, 2);

    Clue footprint = new Clue("Muddy Footprint", "Physical", 
        "Size 11 boot print heading toward library", 3, 7);
    Clue note = new Clue("Torn Note", "Document", 
        "\"Meet me in the conservatory at midnight\"", 6, 4);

    Console.WriteLine(candlestick.GetDescription());
    candlestick.Collect();
    Console.WriteLine(candlestick.GetDescription());

    Console.WriteLine();

    Console.WriteLine(footprint.GetDescription());
    footprint.Discover();
    Console.WriteLine(footprint.GetDescription());
}
```

### Expected Output
```
=== MILESTONE 2: Testing Inheritance ===

Candlestick (Melee) - Available at (5, 5)
Candlestick has been collected!
Candlestick (Melee) - Collected at (5, 5)

Clue: Muddy Footprint (Physical) - Not yet discovered at (3, 7)

Clue discovered: Size 11 boot print heading toward library
Clue: Muddy Footprint (Physical) - "Size 11 boot print heading toward library" at (3, 7)
```

### Milestone Questions
- Why is `GamePiece` marked as `abstract`?
- What is the purpose of the `base()` constructor call?
- Can you create an instance of `GamePiece` directly?

## Milestone 3: Polymorphism

### Hints

> [!Note]  
> **Polymorphism** allows objects of different types to be treated through a common interface or base class. This enables you to write code that works with the interface/base type and automatically works with all implementations/derived types.

### Tasks

#### **3.1: Create the `Room` class**

Create a new file called `Room.cs` in the NotClue project.

Your class must:
- Implement `IDescribable` interface
- Have auto-implemented property `Name` (`string`)
- Have an auto-implemented property `Contents` of type `List<GamePiece>`
- Have a constructor that takes one parameter: `name` (`string`)
  - Set `Name` from parameter
  - Initialize `Contents` to a new empty `List<GamePiece>()`
- Have a method `AddPiece` that takes one parameter: `piece` (`GamePiece`) and returns `void`
  - Add the piece to `Contents`
  - Print: "{piece.Name} added to {Name}"
- Have a method `ListContents` that takes no parameters and returns `void`
  - Print a blank line
  - Print: "=== {Name} Contents ==="
  - If `Contents.Count` is 0, print "Empty"
  - Otherwise, loop through `Contents` and print each piece's description with "  - " prefix
- Implement `GetDescription`:
  - Return: "{Name} - Contains {Contents.Count} items"

#### **3.2: Create the `GameBoard` class**

Create a new file called `GameBoard.cs` in the NotClue project.

Your class must:
- Have a private field `_allPieces` of type `List<GamePiece>`
- Have a private field `_rooms` of type `List<Room>`
- Have a constructor that takes no parameters
  - Initialize both lists to new empty lists
- Have a method `AddPiece` that takes a `GamePiece` parameter and returns `void`
  - Add it to `_allPieces`
- Have a method `AddRoom` that takes a `Room` parameter and returns `void`
  - Add it to `_rooms`
- Have a method `MoveAllPieces` that takes two int parameters (`deltaX`, `deltaY`) and returns `void`
  - Print a blank line
  - Print: "Moving all pieces by ({deltaX}, {deltaY})..."
  - Loop through `_allPieces` and for each piece:
    - Call `Move(deltaX, deltaY)` on the piece
    - Print: "  {piece.Name} now at {piece.GetPosition()}"
- Have a method `DisplayAllPieces` that takes no parameters and returns `void`
  - Print a blank line
  - Print: "=== All Game Pieces ==="
  - Loop through `_allPieces` and print each piece's description
- Have a method `DisplayAllRooms` that takes no parameters and returns `void`
  - Print a blank line
  - Print: "=== All Rooms ==="
  - Loop through `_rooms` and print each room's description

#### **3.3: Test polymorphism**

Update `Main()` in `NotClueGame/Program.cs`:

> [!Note]
>
> You can  add this code after the existing code in `Main`. Either comment out what is there already, or just leave it in. 

```csharp
static void Main(string[] args)
{
    Console.WriteLine("=== MILESTONE 3: Testing Polymorphism ===");

    GameBoard board = new GameBoard();

    // Add different types - all are `GamePiece`s
    Weapon knife = new Weapon("Knife", "Melee", 1, 1);
    Weapon rope = new Weapon("Rope", "Tool", 2, 2);
    Clue bloodstain = new Clue("Bloodstain", "Physical", 
        "Type O-negative blood on carpet", 3, 3);
    Clue letter = new Clue("Letter", "Document", 
        "Threatening letter from unknown sender", 4, 4);

    board.AddPiece(knife);
    board.AddPiece(rope);
    board.AddPiece(bloodstain);
    board.AddPiece(letter);

    // Polymorphism in action!
    board.DisplayAllPieces();
    board.MoveAllPieces(1, 1);
    board.DisplayAllPieces();

    // Create rooms
    Room library = new Room("Library");
    Room ballroom = new Room("Ballroom");

    library.AddPiece(knife);
    library.AddPiece(bloodstain);
    ballroom.AddPiece(rope);
    ballroom.AddPiece(letter);

    library.ListContents();
    ballroom.ListContents();
}
```

### Expected Output
```
=== MILESTONE 3: Testing Polymorphism ===

=== All Game Pieces ===
Knife (Melee) - Available at (1, 1)
Rope (Tool) - Available at (2, 2)
Clue: Bloodstain (Physical) - Not yet discovered at (3, 3)
Clue: Letter (Document) - Not yet discovered at (4, 4)

Moving all pieces by (1, 1)...
  Knife now at (2, 2)
  Rope now at (3, 3)
  Bloodstain now at (4, 4)
  Letter now at (5, 5)

=== All Game Pieces ===
Knife (Melee) - Available at (2, 2)
Rope (Tool) - Available at (3, 3)
Clue: Bloodstain (Physical) - Not yet discovered at (4, 4)
Clue: Letter (Document) - Not yet discovered at (5, 5)

Knife added to Library
Bloodstain added to Library
Rope added to Ballroom
Letter added to Ballroom

=== Library Contents ===
  - Knife (Melee) - Available at (2, 2)
  - Clue: Bloodstain (Physical) - Not yet discovered at (4, 4)

=== Ballroom Contents ===
  - Rope (Tool) - Available at (3, 3)
  - Clue: Letter (Document) - Not yet discovered at (5, 5)
```

### Milestone Questions
- Why can `GameBoard` store both `Weapon` and `Clue` in the same list?
- What allows `MoveAllPieces()` to work on different types?
- How does polymorphism make the code more flexible?

## Milestone 4: Multiple Interfaces

### Hints

> [!Note] 
> A class can implement multiple interfaces but can only inherit from one base class. This allows you to combine different contracts (interfaces) to create flexible designs.

### Tasks

#### **4.1: Create additional interfaces**

Create `ICollectible.cs` in the `NotClue` project.

Your interface must have:
- A `bool` property `IsCollected` with `get` and `set`
- A method `Collect` that takes a `Player` parameter and returns `void`
- A method `Drop` that takes no parameters and returns `void`

Create `IInteractable.cs` in the `NotClue` project.

Your interface must have:
- A method `Interact` that takes a `Player` parameter and returns `void`
- A method `CanInteract` that takes no parameters and returns a `bool`

#### **4.2: Update the `Weapon` class**

Modify your existing `Weapon.cs` to also implement `ICollectible` and `IInteractable`.

Add these members:
- Add an auto-implemented property `CollectedBy` of type `Player` (can be null)
- Update your constructor to also set `CollectedBy` to `null`
- Modify your existing `GetDescription()` method:
  - If `IsCollected` is true AND `CollectedBy` is not null, return: "{Name} ({Type}) - Collected by {CollectedBy.Name}"
  - Otherwise return: "{Name} ({Type}) - Available at {GetPosition()}"
- Implement `Collect(Player player)`:
  - If NOT `IsCollected`:
    - Set `IsCollected` to true
    - Set `CollectedBy` to the player parameter
    - Print: "{player.Name} collected {Name}"
  - If `IsCollected`:
    - Print: "{Name} is already collected by {CollectedBy.Name}"
- Implement `Drop()`:
  - If `IsCollected`:
    - Print: "{CollectedBy.Name} dropped {Name}"
    - Set `IsCollected` to false
    - Set `CollectedBy` to null
- Implement `Interact(Player player)`:
  - If `CanInteract()` returns true:
    - Call `Collect(player)`
  - Otherwise:
    - Print: "{player.Name} tries to interact with {Name} but it's already taken"
- Implement `CanInteract()`:
  - Return the opposite of `IsCollected` (return true if NOT collected)

#### **4.3: Update the `Clue` class**

Modify your existing `Clue.cs` to also implement `IInteractable`.

Add these members:
- Implement `Interact(Player player)`:
  - If `CanInteract()` returns true:
    - Call `Discover(player)` (you'll create this)
  - Otherwise:
    - Print: "{player.Name} examines {Name} again: \"{Information}\""
- Implement `CanInteract()`:
  - Return the opposite of `IsDiscovered`
- Add a new method `Discover(Player player)` that returns void:
  - Set `IsDiscovered` to true
  - Print a blank line
  - Print: "{player.Name} discovered a clue!"
  - Print: "{Name}: \"{Information}\""

#### **4.4: Test multiple interfaces**

Update `Main()` in `NotClueGame/Program.cs`:

> [!Note]
>
> You can  add this code after the existing code in `Main`. Either comment out what is there already, or just leave it in. 

```csharp
static void Main(string[] args)
{
    Console.WriteLine("=== MILESTONE 4: Testing Multiple Interfaces ===");

    Player plum = new Player("Professor Plum", "Purple");
    Player green = new Player("Mr. Green", "Green");

    Weapon wrench = new Weapon("Wrench", "Tool", 0, 0);
    Clue fingerprint = new Clue("Fingerprint", "Physical", 
        "Clear thumbprint on doorknob", 1, 1);

    Console.WriteLine("\n--- Interacting with items ---");
    wrench.Interact(plum);
    fingerprint.Interact(plum);

    Console.WriteLine("\n--- Trying to interact again ---");
    wrench.Interact(green);
    fingerprint.Interact(green);

    Console.WriteLine("\n--- Dropping and picking up ---");
    wrench.Drop();
    wrench.Interact(green);

    // Demonstrate working with IInteractable
    Console.WriteLine("\n--- Polymorphism with IInteractable ---");
    List interactables = new List();
    interactables.Add(new Weapon("Lead Pipe", "Melee", 5, 5));
    interactables.Add(new Clue("Witness Statement", "Testimony", 
        "I saw someone in a red coat at 9 PM", 6, 6));

    foreach (IInteractable item in interactables)
    {
        item.Interact(plum);
    }
}
```

### Expected Output
```
=== MILESTONE 4: Testing Multiple Interfaces ===

--- Interacting with items ---
Professor Plum collected Wrench

Professor Plum discovered a clue!
Fingerprint: "Clear thumbprint on doorknob"

--- Trying to interact again ---
Professor Plum tries to interact with Wrench but it's already taken
Mr. Green examines Fingerprint again: "Clear thumbprint on doorknob"

--- Dropping and picking up ---
Professor Plum dropped Wrench
Mr. Green collected Wrench

--- Polymorphism with IInteractable ---
Professor Plum collected Lead Pipe

Professor Plum discovered a clue!
Witness Statement: "I saw someone in a red coat at 9 PM"
```

### Milestone Questions
- What interfaces does `Weapon` implement?
- Why can both `Weapon` and `Clue` be stored in `List<IInteractable>`?
- What's the difference between implementing multiple interfaces vs inheriting from multiple classes?

