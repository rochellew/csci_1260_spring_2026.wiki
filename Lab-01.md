# File Systems & File I/O: Practice
This lab will have a lot of code that you can copy with TODO comments that need to be filled out by you. See the rubric for grade breakdowns on this assignment. 

This first section ('Practice') is designed to reinforce concepts shown in class. How you organize this code is up to you, but any "tests" of the methods should be in a location easily located by myself or the graders. 

You may choose to employ comment blocks to label things in your code, or separate your project into separate files for classes and a driver / main class for testing. 

## Setup
Create a new `Console Application` project called `Lab_01_Practice`. Name your solution `Lab_01_Solution`. You'll use the following `using` statements throughout this exercise.

```cs
using System;
using System.IO;
using System.Collections.Generic;
using System.Text.Json;
using System.Linq;
```

## Part 1: File Path Basics

Use the following code as a ference if you need it!
```cs
// Combine paths (this works cross-platform, regardless of OS)
string path = Path.Combine("data", "books.txt");

// Get individual parts of a path
string fileName = Path.GetFileName(path);          // "books.txt"
string extension = Path.GetExtension(path);        // ".txt"
string directory = Path.GetDirectoryName(path);    // "data"

// Get thg current directory
string currentDir = Directory.GetCurrentDirectory();
```

### 1.1 Path Explorer
Write a method that prints information about a given file path. 

```cs
public static void ExploreFilePath(string filePath) {
    // TODO: Print the follwing information about the file path:
    // - Full path
    // - Directory name
    // - File name
    // - Extension
    // - File name without extension
}

// Test it - note that you'll need to create these folders/file for this to work. 
ExploreFilePath("documents/notes/todo.txt");
```

## Part 2: Working with Directories (Folders)

### 2.1 Setup Project Structure
Create the following directory structure for this part of the lab. 

```cs 
Directory.CreateDirectory("data");
Directory.CreateDirectory("output");
Directory.CreateDirectory("logs");
```

### 2.2 Directory Lister
Complete the following method to list all files in a directory.

```cs
public static void ListDirectoryContents(string directoryPath) {
    // TODO: Check if the directory exists
    // TODO: Print all files in the directory
    // TODO: Print all subdirectories
}

// Test it:
ListDirectoryContents("data");
```

### 2.3 Find Files by Extension
Complete the following method.
```cs
public static List<string> FindFilesByExtension(string directory, string extension) {
    // TODO: Return a list of all files with the given extension
    // Hint: Use Directory.GetFiles with a search pattern like "*.txt"
    return new List<string>();
}

// Test it:
var txtFiles = FindFilesByExtension("data", ".txt");
```
## Part 3: Reading Files
### 3.1 Read and Display
Create a sample file first:

```cs
// Run this codde once to create your test file
File.WriteAllText("data/sample.txt", "Line1\nLine2\Line3\nLine4\nLine5");
```

Now, implement this reader method.

```cs
public static void DisplayFileContents(string filePath) {
    // TODO: Read all lines from the ifle 
    // TODO: Display each line with its line number
    // Format: "1: Line 1"
}

// Test it:
DisplayFileContents("data/sample.txt");
```

### 3.2 Line Counter

Implement the following method using the previous text file. 

```cs
public static int CountLines(string filePath) {
    // TODO: Return the number of lines in the file
    return 0; // replace this 
}

// Test it:
int numLines = CountLines("data/sample.txt");
Console.WriteLine($"There are {numLines} lines in the file.");
```

### 3.3 Word Finder

```cs
public static List<string> FindLinesContaining(string filePath, string searchTerm) {
    // TODO: Return all lines that contain the search term (case-insensitive)
    return new List<string>();
}

// Test it:
var results = FindLinesContaining("data/sample.txt", "Line");
```
> Hint: You can use [LINQ](https://learn.microsoft.com/en-us/dotnet/csharp/linq/) to help with this or the `Contains` method from the `String` class.

## Part 4: Writing Files
### 4.1 Simple Logger
Implement a `Logger` class that appends timestamped messages. 

```cs
public class Logger {
    private string _logFilePath;

    public Logger(string logFilePath) {
        _logFilePath = logFilePath;
        // TODO: Ensure the directory exists
    }

    public void Log(string message) {
        // TODO: Append message with timestamp
        // Hint: Use a DateTime object converted to a string
        // Format: "[2026-01-27 11:48:33] message" 
    }

    public void LogError(string error) {
        // TODO: Log with "ERROR: " prefix
    }

    public void LogInfo(string info) {
        // TODO: Log with "INFO: " prefix
    }
}

// Test it:
Logger logger = new Logger("logs/app.log");
logger.Log("Application started");
logger.LogInfo("Processing data");
logger.LogError("Something went wrong");
```
## Part 5: CSV Files

### 5.1 Student Class
Note that the `Student` class shown below uses **properties**. 

You can read more about C#'s properties [here](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties). 
```cs
public class Student {
    public int Id { get; set; }
    public string Name { get; set; }
    public string Major { get; set; }
    public double Gpa { get; set; }

    public override string ToString() {
        return $"[{Id}] {Name} - {Major} (GPA: {Gpa:F2})";
    }
}
```

### 5.2 CSV Reader
```cs
public static List<Student> ReadStudentsFromCsv(string filePath) {
    List<Student> students = new List<Student>();

    // TODO: Read the CSV file
    // TODO: Skip the header row
    // TODO: Parse each line and create Student objects
    // Format: Id,Name,Major,GPA

    return students;
}
```

### 5.3 CSV Writer
```cs
public static void WriteStudentsToCsv(string filePath, List<Student> students) {
    // TODO: Write the header row: Id,Name,Major,GPA
    // TODO: Write each student as a CSV row
}
```

### 5.4 Test Your CSV Code
```cs
// Create some test data
var students = new List<Student> {
    new Student { Id = 1, Name = "Rocky Balboa", Major = "Physical Education", Gpa = 2.7},
    new Student { Id = 2, Name = "Ellen Ripley", Major = "Engineering", Gpa = 3.9},
    new Student { Id = 2, Name = "Walter White", Major = "Chemistry", Gpa = 4.0}
};

// Write to CSV
WriteStudentsToCsv("data/students.csv", students);

// Read it back
var loadedStudents = ReadStudentsFromCsv("data/students.csv");
foreach(var student in loadedStudents) {
    Console.WriteLine(student);
}
```
## Part 6: JSON Files

### 6.1 Game State Class

```cs
public class GameState {
    public string PlayerName { get; set; }
    public int Level { get; set; }
    public int Health { get; set; }
    public int Score { get; set; }
    public List<string> Inventory { get; set; }
}
```

### 6.2 Save Manager

```cs
public class SaveManager {
    private string _saveDirectory;
    
    public SaveManager(string saveDirectory) {
        _saveDirectory = saveDirectory;
        Directory.CreateDirectory(_saveDirectory);
    }

    public void SaveGame(GameState state, string saveDirectory) {
        // TODO: Serialize the GameState to JSON
        // TODO: Save to: _saveDirectory/saveName.json
    }

    public GameState LoadGame(string saveName) {
        // TODO: Check if the save file exists
        // TODO: Read and deserialize the JSON
        // TODO: Return the GameState
        return null;
    }

    public List<string> ListSaves() {
        // TODO: Get all .json files in _saveDirectory
        // TODO: Return just the file names (without the .json extension)
        return new List<string>();
    }

    public bool DeleteSave(string saveName) {
        // TODO: Delete the save file if it exists
        // TODO: Return `true` if deleted, `false` if the file didn't exist
        return false;
    }
}
```

### 6.3 Test Your Save Manager
```cs 
var saveManager = new SaveManager("saves");

// Create a new game state
var state = new GameState {
    PlayerName = "Beatrix Kiddo",
    Level = 99,
    Health = 85,
    Score = 88000,
    Inventory = new List<string> {"Katana", "Yellow Armor", "Health Potion", "Spite"}
};

// Save the game state to a file
saveManager.SaveGame(state, "quicksave");

// Load it back in
var loadedState = saveManager.LoadGame("quicksave");
Console.WriteLine($"Loaded: {loadedState.PlayerName}, Level {loadedState.Level}");

// List all saves
var saves = saveManager.ListSaves();
Console.WriteLine($"Available saves: {string.Join(", ", saves)}");
```

# File Systems & File I/O: Execution

This second section ('Execution') is designed to put all of the pieces together from the 'Practice' section. 

## Setup
Make a **second project** called `Lab_01_Execution` in the **same solution** (`Lab_01_Solution`). 

> Hint: Make sure to swap your active project from `Lab_01_Practice` to `Lab_01_Execution` in Visual Studio / Rider if it doesn't swap automatically.

### Part 1: Book Catalog

Using the starter code below, build a complete book catalog system that can:
* Add books
* List all books
* Search for books
* Save / load from JSON
* Export to CSV

**Make sure you're reading the `TODO` comments carefully in the code.**

```cs
public class Book {
    public int Id { get; set; }
    public string Title { get; set; }
    public string Author { get; set; }
    public int Year { get; set; }
    public string Genre { get; set; }

    public override string ToString() {
        return $"[{Id}] {Title} by {Author} ({Year}) - {Genre}";
    }
}

public class BookCatalog {
    private List<Book> _books;
    private string _dataFile;
    private int _nextId;

    public BookCatalog(string dataFile) {
        _dataFile = dataFile;
        _books = new List<Book>();
        _nextId = 1;
        LoadFromFile();
    }

    public void AddBook(string title, string author, int year, string genre) {
        // TODO:
        // 1. Create a new Book object with _nextId
        // 2. Add to _books
        // 3. Increment _nextId by 1
    }

    public void RemoveBook(int id) {
        // TODO: Find and remove the book with the given id from _books
    }

    public void ListAllBooks() {
        // TODO: Display all books in _books
    }

    public List<Book> SearchByTitle(string searchTerm) {
        // TODO: Return all books where title contains searchTerm
        return new List<Book>(); // this will change
    }

    public List<Book> SearchByAuthor(string author) {
        // TODO: Return all books by the given author (case-insensitive)
        return new List<Book>(); // this will change
    }

    public List<Book> FilterByGenre(string author) {
        // TODO: Return all books in the given genre (case-insensitive)
        return new List<Book>(); // this will change
    }

    public void SaveToFile() {
        // TODO: Serialize _books to JSON and save to _dataFile
    }

    private void LoadFromFile() {
        // TODO: Load books from _dataFile if it exists
        // TODO: Update _nextId to be 1 more than the highest-existing ID
    }

    public void ExportToCsv(string csvFile) {
        // TODO: Export all books to a CSV file
        // Format: Id,Title,Author,Year,Genre
    }
}
```
### Part 2: The Menu
We have a lot of setup here with the `Book` and `Book` catalog class; to centralize your logic flow, you will implement an interactive menu.

```cs
public static void Main() {
    var catalog = new BookCatalog("data/books.json");

    while(true) {
        Console.WriteLine("\n======= Book Catalog =======");
        Console.WriteLine("1. Add book");
        Console.WriteLine("2. List all books");
        Console.WriteLine("3. Search by title");
        Console.WriteLine("4. Search by author");
        Console.WriteLine("5. Filter by genre");
        Console.WriteLine("6. Remove book");
        Console.WriteLine("7. Export to CSV");
        Console.WriteLine("8. Save and Exit");
        Console.Write("Choose an option: ");

        string choice = Console.ReadLine();

        // TODO: Implement the menu system
        // Handle each option appropriately
        // Hint: Use a `switch` statement instead of `if-else` statements
    }
}
```

# Error Handling Tips
You can use the following code to error handling to your lab.

```cs
// Always check for file existence
if (!File.Exists(filePath)) {
    Console.WriteLine("File not found!");
    return;
}

// Use try-catch blocks for file operations
try {
    string content = File.ReadAllText(filePath);
} catch (FileNotFoundException) {
    Console.WriteLine("File not found!");
} catch (IOException ex) {
    Console.WriteLine($"IO Eror: {ex.Message}");
}
```

# Grading
> Note: I provided Google's NotebookLM with this `.md` file and had it generate the following rubric (with the 'Execution' part weighted much heavier than the 'Practice' part).

> If there are issues with the rubric, *please* let me know -- the graders and I will be using this as a framework, but will likely not follow it to the letter; this is a lab, after all, and should be used as a good practice tool. **I don't want people fretting over the grade.**

## Total Points: 100

| Category | Task | Points | Description |
|----------|------|--------|-------------|
| **Practice** | **Parts 1-6** | **30** | **Foundational exercises and warm-up tasks** |
| | Part 1: File Paths | 3 | `ExploreFilePath()` method correctly displays all path components |
| | Part 2: Directories | 5 | Directory setup, `ListDirectoryContents()`, and `FindFilesByExtension()` implemented |
| | Part 3: Reading Files | 5 | `DisplayFileContents()`, `CountLines()`, and `FindLinesContaining()` work correctly |
| | Part 4: Writing Files | 5 | `Logger` class implemented with proper timestamping and file appending |
| | Part 5: CSV Files | 6 | `ReadStudentsFromCsv()` and `WriteStudentsToCsv()` functional |
| | Part 6: JSON Files | 6 | `SaveManager` class with `SaveGame()`, `LoadGame()`, and `ListSaves()`working |
| **Execution** | **Part 7: Book Catalog** | **70** | **Complete application demonstrating mastery** |
| | Book Class | 5 | Proper properties and `ToString()` implementation |
| | BookCatalog - Add/Remove | 10 | `AddBook()` and `RemoveBook()` work correctly with ID management |
| | BookCatalog - Display | 5 | `ListAllBooks()` displays all books in a readable format |
| | BookCatalog - Search/Filter | 15 | `SearchByTitle()`, `SearchByAuthor()`, and `FilterByGenre()` all implemented and functional |
| | BookCatalog - Persistence | 15 | `SaveToFile()` and `LoadFromFile()` properly serialize/deserialize; ID tracking preserved |
| | BookCatalog - Export | 5 | `ExportToCsv()` creates valid CSV with proper formatting |
| | Interactive Menu | 5 | Complete menu system handles all 8 options with proper input validation |
| | UML Class Diagram | 5 | Create a UML class diagram for the `Book` and `BookCatalog` classes showing the correct relationship |
| | Error Handling | 5 | Try-catch blocks used appropriately; graceful handling of file errors and invalid input |
| **Total** | | **100** | |

## Grading Notes

- **Practice sections (30 points)** are graded on completion and basic functionality. Partial credit awarded for attempted solutions.
- **Execution section (70 points)** requires demonstrable working code. The application should run without crashes.
- **Code Quality**: While not explicitly scored, clean, readable code may earn bonus consideration. Extremely poor code quality may result in point deductions.


## Submission Requirements

1. Zip your solution and submit to D2L by the specified due date
2. Include any data files created during testing (JSON, CSV)
3. Include your UML class diagram for the `Book` and `BookCatalog` classes and their relationship