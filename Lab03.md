# Lab 3: OOP Concepts, SOLID Principles, UML, and Documentation Standards

Dang, that's a lot of words -- this lab is **much less** focused on programming or C# syntax, and more based on conceptual understanding of the key concepts we've covered so far. 

## Lab Overview & Format
This is a research and design lab in which you will eplore OOP concepts, study SOLID principles, and create UML class diagrams to document system designs. This will prepare you for the dreaded **PROJECT 1** where you will apply these concepts in a real codebase

Your created artifact for this lab will be a report (**.docx**) containing the information described in the following instructions. Make sure that your report is organized into clearly-labeled sections. 

> [!Warning] 
> You may use external resources to help you research topics for this lab (e.g., Microsoft Documentation, my lecture materials, my code examples, Reddit, ChatGPT, etc.) but you MUST cite any tools used in an APA-formatted *References* section at the end of your report. 
>
> **ALL** work in your report MUST be your own. Copy/pasting content from one of these resources will result in a grade reduction. See the course syllabus for the academic misconduct policy. 

## Learning Objectives
By the end of this lab yo u should be able to:
* Explain fundamental OOP concepts (classes, constructors, interfaces, inheritance)
* Identify and apply each SOLID principle
* Create UML class diagram s from written descriptions
* Use UML as a form of design documentation
* Understand _when_ to use interfaces vs abstract classess

## Part 1: Object-Oriented Concepts & SOLID Principles

### 1.1 Classes, Constructors, & Interfaces

Answer the following questions (in your own words) about fundamental OOP concepts:

#### Classes & Constructors

- What is the purpose of a constructor? Explain in 2-3 sentences what constructors do and when they are called in a program.

- What happens when a child class constructor is called? Describe the order of execution between parent and child constructors. 

- Give an example of where a class might need 2-3 different constructors. Explain the purpose of each constructor. 

#### Interfaces vs Abstract Classes

- List at least three major differences between interfaces and abstract classes in C#. 

- For each scenario below, state whether you would use na interface or an abstract class, and why:
    
    - Defining a payment processing contract that multiple unrelated classes will implement 
    - Creating a base "Vehicle" that shares comomon code for `Car`, `Truck`, and `AircraftCarrier`
    - Ensuring all database repositories have `Save()` and `Load()` methods 
- Why can a class implement multiple interfaces but only inherit from one parent class? What problem does this solve?

#### Properties & Encapsulation

- What is the difference between a **public field** and an **auto-implemented property**? When should you use each?

- Explain when you would use each of the following access modifiers.
    - `public`
    - `private`
    - `protected`
    - `internal`
    - `sealed`

### 1.2 SOLID Principles
For each of the five SOLID principles, answer the following questions (in your own words). 

#### Requirements for each principle:

1. **Principle Name**: [S/O/L/I/D - write out the full name]
2. **Definition**: In your own words, what does this principle mean? (2-3 sentences)
3. **Why it matters**: What problem does this principle solve? (2-3 sentences)
4. **Real-world analagy**: Provide a non-programming example that illustrates this principle (e.g., "A restaurant kitchen where the chef only cooks, the dishwasher only cleans, and the server only serves is like SRP...").
5. **Red flag indicators**: How can you tell when code violates this principle? List 2-3 warning signs. 
6. **Quick example**: Provide a one-sentence description of a class that would violate this principle (e.g., "For SRP, a Student class that calculates GPA, sends emails, saves data to a database, and generates reports...")

Follow this template in your report for each of the five SOLID principles. 

## Part 2: UML Class Diagrams

> [!Note]
> The modifier symbols in UML are `+` for public, `-` for private, and `#` for protected. 
> To mark abstract classes or methods, remember to *italicize* their name. 
> To mark interfaces, use the `<<interface>>` stereotype above the interface's name. 

### 2.1 Draw UML Diagrams from dexcriptions

For the threee scenarios below, create a UML class diagram showing **all classes**, **their members**, and **relationships**. 

> [!Note]
> Use a drawing software (e.g., DrawIO, LucidChart, Astah, etc.) to create these UML diagrams, export them as an image file, and place the image file in your report. 

> [!Note]
> Unless specified, assume all members have the `public` modifier. If a method does not specify what it returns, assume that method to be `void`.  

> [!Warning]
> Do not use Mermaid to create these diagrams for your report. I want you to get some exposure to creating them "manually". 

#### Scenario A: Online Shopping System
Create a UML diagram for an online shopping system with the following requirements. 

**Classes**:
- `Product` - represents items for sale
    - **Fields**: _productID (private int)
    - **Properties**: ProductID (int), Name (string), Price (decimal), StockQuantity (int)
    - **Methods**: IsInStock() returns a bool
- `ShoppingCart` - holds products customer wants to buy
    - **Properties**: Items (List of Product), CustomerId (int)
    - **Methods**: AddProduct(Product), RemoveProduct(int productId), GetTotal() returns decimal
- `Customer` - represents a buyer
    - **Properties**: CustomerId (int), Name (string), Email (string), ShoppingCart
    - **Methods**: Checkout() returns bool
- `Order` - represents a completed purchase
    - **Properties**: OrderId (int), Customer, OrderDate (DateTime), TotalAmount (decimal)
    - **Methods**: GenerateReceipt() returns string

The relationships between these classes are described below. 
- `Customer` HAS-A `ShoppingCart` (composition - cart belongs to the customer)
- `ShoppingCart` contains multiple `Product`s (aggregation - products exist independently of the cart)
- `Order` is created from a `Customer` (association)

#### Scenario B: University Course System
Create a UML diagram for a university course enrollment system:
**Classes**:
- `Person` (abstract class)
    - **Properties**: Id (int), Name (string), Email (string)
    - **Methods**: abstract GetInfo() returns string
- `Student` (inherits from `Person`)
    - **Properties**: GPA (double), MajorCode (string)
    - **Methods**: override GetInfo(), EnrollInCourse(Course)
- `Instructor` (inherits from Person)
    - **Properties**: Department (string), OfficeNumber (string)
    - **Methods**: override GetInfo(), AssignGrade(Student, char)
- `Course`
    - **Properties**: CourseCode (string), Title (string), Credits (int), MaxStudents (int)
    - **Methods**: AddStudent(Student) returns bool, IsFull() returns bool
- `INotifiable` (interface)
    - **Methods**: SendNotification(string message)

The relationships between these classes are described below. 
- `Student` and `Instructor` both inherit from `Person`
- Both `Student` and `Instructor` implement `INotifiable`
- `Course` has multiple `Student`s enrolled (aggregation)
- `Course` has one `Instructor` (association)

> [!Note]
> Make sure to show Person as abstract and INotifiable as an interface.

#### Scenario C: Gaming System (Design Your Own)
You are designing classes for a role-playing game. Create a UML diagram based on the following description.

**Requirements**:
- Multiple character types (e.g., Warrior, Mage, Rogue) that **share common attributes**
- All characters can attack and defend 
- Characters have an inventory of items
- Some items are weapons, some are armor, some are consumables
- Different character types have different special abilities

Follow the steps below to create the UML diagram for this scenario. 
1. Desgin the class structure (what classes/interfaces do you need?)
2. Determine relationships (inheritance, composition, interfaces)
3. Define key properties and methods for each class
4. Draw the complete UML diagram

This one is intentionally open-ended, so use your best judgement to create a good design that follows SOLID principles. 

### Part 3: Documentation Standards
For the `Student` class desceibed in Part 2, write the complete **XML documentation** (NOT THE CODE) for a parameterized constructor that would set all property values to the value of the parameters. The headr for this constructor is shown below to help you get started.
```cs
public class Student(int id, string name, string email, double gpa, string majorCode`))
```

Your XML documentation should include at least the following tags that contain appropriate data.

- `<summary>`
- `<param>`
- `<example>`
- `<remarks>`

> [!Note]
> I would recommend writing this XML documentation in VS Code, Visual Studio, or Rider, and pasting a clear, legible screenshot of it in your report. 

## Submission & Grading
Submit your **.docx** report to the drop box on D2L by the specified due date. 

> [!Note]
> It is recommended to name your report using the following naming convention
>
> `LastnameFirstnameLab03.docx`

The following rubric will be used to grade your submission.

| Category | Points | Description |
|----------|--------|-------------|
| **Part 1.1: OOP Concepts** | 20 | Complete, accurate answers to all questions |
| **Part 1.2: SOLID Principles** | 30 | Thorough understanding of all five principles (6 pts each) |
| **Part 2: UML Diagrams** | 30 | Accurate diagrams with proper symbols and relationships |
| **Part 3: Documentation** | 20 | Professional-quality XML documentation |
| **Total** | 100 | |