# Lab 4 - Data Strctures Practice

## Overview
This lab will provide you with practice using the data structures we discussed in class (no 3D arrays) in C#. All of the *driver* code has been prewritten and provided to you -- you only need to implement the TODO sections in each method.

## Setup
1. Create a new Console application named `CSCI_1260_Lab_4`
2. Copy the provided code into your `Program.cs` file
3. Complete each method by replacing the TODO comments with working code
4. Test each menu option to verify your implementation

> [!Note]
> I would recommend starting with the LINQ section FIRST, as it will remove the code that will prevent this project from building and compiling.

## Prewritten Code (Copy This)

```cs
using System;
using System.Collections.Generic;
using System.Linq;

namespace DataStructuresLab
{
    class Program
    {
        static void Main(string[] args)
        {
            bool running = true;

            while (running)
            {
                Console.WriteLine("\n=== DATA STRUCTURES LAB ===");
                Console.WriteLine("1. 2D Array - Seat Chart");
                Console.WriteLine("2. Jagged Array - Student Grades");
                Console.WriteLine("3. Stack - Undo System");
                Console.WriteLine("4. Queue - Print Queue");
                Console.WriteLine("5. List - Task Manager");
                Console.WriteLine("6. Dictionary - Phone Book");
                Console.WriteLine("7. LINQ - Filter and Sort");
                Console.WriteLine("8. Exit");
                Console.Write("\nChoose an option: ");

                string choice = Console.ReadLine();
                Console.WriteLine();

                switch (choice)
                {
                    case "1":
                        TwoDArrayDemo();
                        break;
                    case "2":
                        JaggedArrayDemo();
                        break;
                    case "3":
                        StackDemo();
                        break;
                    case "4":
                        QueueDemo();
                        break;
                    case "5":
                        ListDemo();
                        break;
                    case "6":
                        DictionaryDemo();
                        break;
                    case "7":
                        LinqDemo();
                        break;
                    case "8":
                        running = false;
                        Console.WriteLine("Goodbye!");
                        break;
                    default:
                        Console.WriteLine("Invalid option. Try again.");
                        break;
                }

                if (running)
                {
                    Console.WriteLine("\nPress any key to continue...");
                    Console.ReadKey();
                    Console.Clear();
                }
            }
        }

        // ==================== METHOD 1: 2D ARRAY ====================
        static void TwoDArrayDemo()
        {
            Console.WriteLine("=== 2D ARRAY: MOVIE THEATER SEATING ===\n");

            // Create a 5x8 seat chart (5 rows, 8 seats per row)
            // 'O' = available, 'X' = taken
            char[,] seats = new char[5, 8];

            // TODO: Initialize all seats to 'O' (available)
            // Use nested loops: outer loop for rows, inner loop for columns


            // TODO: Mark some seats as taken ('X')
            // Mark seat at row 0, column 3
            // Mark seat at row 2, column 5
            // Mark seat at row 4, column 2


            // Display the seating chart
            Console.WriteLine("Theater Seating Chart:");
            Console.WriteLine("  0 1 2 3 4 5 6 7");
            
            // TODO: Display the seating chart
            // For each row, print the row number and then each seat
            // Hint: Use nested loops, format output like: "0 O O O X O O O O"


            // TODO: Count and display how many seats are available
            // Loop through the array and count 'O' characters


            // TODO: Check if a specific seat is available
            // Check if seat at row 3, column 4 is available
            // Print "Seat (3, 4) is available" or "Seat (3, 4) is taken"

        }

        // ==================== METHOD 2: JAGGED ARRAY ====================
        static void JaggedArrayDemo()
        {
            Console.WriteLine("=== JAGGED ARRAY: STUDENT GRADES ===\n");

            // Create jagged array - each student has different number of grades
            int[][] grades = new int[4][];

            // TODO: Initialize each student's grades
            // Student 0: grades {85, 90, 78, 92}
            // Student 1: grades {88, 76}
            // Student 2: grades {95, 89, 91, 87, 93}
            // Student 3: grades {72, 85, 79}


            // TODO: Display each student's grades
            // Format: "Student 0: 85, 90, 78, 92"
            // Hint: Use a loop for students, nested loop for their grades


            // TODO: Calculate and display each student's average
            // Format: "Student 0 average: 86.25"


            // TODO: Find which student has the highest average
            // Display: "Student X has the highest average: XX.XX"

        }

        // ==================== METHOD 3: STACK ====================
        static void StackDemo()
        {
            Console.WriteLine("=== STACK: TEXT EDITOR UNDO SYSTEM ===\n");

            Stack<string> undoStack = new Stack<string>();

            // Simulate user actions
            string[] actions = { 
                "Type: Hello",
                "Type: World",
                "Delete: World",
                "Type: C#",
                "Type: Programming"
            };

            Console.WriteLine("User Actions:");
            
            // TODO: Push each action onto the stack and display it
            // Format: "Action: Type: Hello"


            Console.WriteLine("\n--- Performing Undo Operations ---\n");

            // TODO: Undo the last 3 actions
            // Pop from stack and display what's being undone
            // Format: "Undoing: Type: Programming"
            // Make sure to check if stack has items before popping!


            // TODO: Display how many actions remain in the undo stack
            // Format: "Remaining undo actions: X"


            // TODO: Peek at the next action that would be undone (without removing it)
            // Format: "Next undo would be: Type: C#"
            // Make sure stack isn't empty before peeking!

        }

        // ==================== METHOD 4: QUEUE ====================
        static void QueueDemo()
        {
            Console.WriteLine("=== QUEUE: PRINT JOB QUEUE ===\n");

            Queue<string> printQueue = new Queue<string>();

            // TODO: Add 5 print jobs to the queue
            // Job names: "Report.pdf", "Invoice.docx", "Photo.jpg", "Spreadsheet.xlsx", "Presentation.pptx"
            // Display each job as it's added: "Added to queue: Report.pdf"


            Console.WriteLine($"\nTotal jobs in queue: {printQueue.Count}\n");

            Console.WriteLine("--- Processing Print Jobs ---\n");

            // TODO: Process (dequeue) 3 jobs
            // Display each job as it's processed: "Printing: Report.pdf"
            // Make sure to check if queue has items before dequeuing!


            // TODO: Display how many jobs are still waiting
            // Format: "Jobs remaining in queue: X"


            // TODO: Peek at the next job without removing it
            // Format: "Next job to print: Spreadsheet.xlsx"
            // Make sure queue isn't empty before peeking!


            // TODO: Process all remaining jobs
            // Use a while loop to process until queue is empty

        }

        // ==================== METHOD 5: LIST ====================
        static void ListDemo()
        {
            Console.WriteLine("=== LIST: TASK MANAGER ===\n");

            List<string> tasks = new List<string>();

            // TODO: Add 5 tasks to the list
            // Tasks: "Buy groceries", "Finish homework", "Call mom", "Pay bills", "Go to gym"


            // TODO: Display all tasks with numbering
            // Format: "1. Buy groceries"
            //         "2. Finish homework"
            // Hint: Use a for loop with index


            // TODO: Mark "Finish homework" as complete (remove it)
            // Display: "Completed: Finish homework"


            // TODO: Add a new urgent task at the beginning of the list
            // Task: "Emergency - Fix bug"
            // Hint: Use Insert() method at index 0


            // TODO: Display updated task list


            // TODO: Check if "Pay bills" is in the list
            // Display: "Pay bills is on the list" or "Pay bills is not on the list"


            // TODO: Display how many tasks remain
            // Format: "Total tasks: X"

        }

        // ==================== METHOD 6: DICTIONARY ====================
        static void DictionaryDemo()
        {
            Console.WriteLine("=== DICTIONARY: PHONE BOOK ===\n");

            Dictionary<string, string> phoneBook = new Dictionary<string, string>();

            // TODO: Add 5 contacts to the phone book
            // Name -> Phone number
            // "Alice" -> "555-1234"
            // "Bob" -> "555-5678"
            // "Carol" -> "555-9012"
            // "David" -> "555-3456"
            // "Eve" -> "555-7890"


            // TODO: Display all contacts
            // Format: "Alice: 555-1234"


            // TODO: Look up Bob's phone number and display it
            // Use TryGetValue for safe lookup
            // Format: "Bob's number: 555-5678" or "Bob not found"


            // TODO: Try to look up "Frank" (who doesn't exist)
            // Display appropriate message


            // TODO: Update Carol's phone number to "555-0000"


            // TODO: Remove David from the phone book
            // Display: "Removed David from contacts"


            // TODO: Display updated contact list


            // TODO: Count and display total number of contacts
            // Format: "Total contacts: X"


            // TODO: Check if "Eve" exists in the phone book
            // Use ContainsKey
            // Display: "Eve is in contacts" or "Eve is not in contacts"

        }

        // ==================== METHOD 7: LINQ ====================
        static void LinqDemo()
        {
            Console.WriteLine("=== LINQ: STUDENT RECORDS ===\n");

            // Sample data
            List<Student> students = new List<Student>
            {
                new Student { Name = "Alice", Age = 20, GPA = 3.8, Major = "Computer Science" },
                new Student { Name = "Bob", Age = 22, GPA = 3.2, Major = "Mathematics" },
                new Student { Name = "Carol", Age = 19, GPA = 3.9, Major = "Computer Science" },
                new Student { Name = "David", Age = 21, GPA = 3.5, Major = "Physics" },
                new Student { Name = "Eve", Age = 20, GPA = 3.7, Major = "Computer Science" },
                new Student { Name = "Frank", Age = 23, GPA = 2.9, Major = "Mathematics" }
            };

            Console.WriteLine("All Students:");
            foreach (var s in students)
            {
                Console.WriteLine(s);
            }
            Console.WriteLine();

            // TODO 1: Find all students with GPA >= 3.5
            // Use Where() and ToList()
            // Display: "Honor Roll Students (GPA >= 3.5):"
            var honorRoll = null; // Replace null with your LINQ query


            // TODO 2: Get all Computer Science majors
            // Use Where() and ToList()
            // Display: "Computer Science Students:"
            var csStudents = null; // Replace null with your LINQ query


            // TODO 3: Get all student names sorted alphabetically
            // Use Select() to get just names, then OrderBy()
            // Display: "Students (Alphabetical):"
            var sortedNames = null; // Replace null with your LINQ query


            // TODO 4: Find the student with the highest GPA
            // Use OrderByDescending() and First()
            // Display: "Top Student: Name (GPA: X.X)"
            var topStudent = null; // Replace null with your LINQ query


            // TODO 5: Calculate average GPA of all students
            // Use Average() with lambda expression
            // Display: "Average GPA: X.XX"
            double avgGPA = 0.0; // Replace with your LINQ query


            // TODO 6: Count how many students are age 20
            // Use Count() with condition
            // Display: "Students age 20: X"
            int age20Count = 0; // Replace with your LINQ query


            // TODO 7: Check if any student has GPA below 3.0
            // Use Any() with condition
            // Display: "Any students below 3.0 GPA: True/False"
            bool anyBelow3 = false; // Replace with your LINQ query


            // TODO 8: Get students grouped by major (Advanced)
            // Use Where, Select, and Distinct to get unique majors
            // Then for each major, display students in that major
            Console.WriteLine("\nStudents by Major:");
            // Your code here

        }
    }

    // Student class for LINQ demo
    class Student
    {
        public string Name { get; set; }
        public int Age { get; set; }
        public double GPA { get; set; }
        public string Major { get; set; }

        public override string ToString()
        {
            return $"""
                "{Name} - Age: {Age}, GPA: {GPA}, Major: {Major}"
            """;    
        }
    }
}
``` 

## What You need to Do
For each method, replace the `// TODO:` comments with working code:
### Method 1: `TwoDArrayDemo`
- Initialize 2D array
- Mark specific seats as taken
- Display seating chart with formatting
- Count available seats
- Check if specific seat is available

### Method 2: `JaggedArrayDemo`

- Initialize jagged array with different sized arrays
- Display each student's grades
- Calculate and display averages
- Find student with highest average

### Method 3: `StackDemo`

- Push actions onto stack
- Pop actions (undo) with null checks
- Display stack count
- Peek at next item

### Method 4: `QueueDemo`

- Enqueue print jobs
- Dequeue jobs with null checks
- Display queue count
- Peek at next item
- Process all remaining jobs

### Method 5: `ListDemo`

- Add items to list
- Display with numbering
- Remove item by value
- Insert at beginning
- Check if contains
- Display count

### Method 6: `DictionaryDemo`

- Add key-value pairs
- Display all entries
- Lookup with `TryGetValue`
- Update value
- Remove entry
- Check `ContainsKey`

### Method 7: `LinqDemo`

- `Where()` to filter
- `Select()` to transform
- `OrderBy()` to sort
- `First(`) to get single item
- `Average()` for calculations
- `Count()` with condition
- `Any()` to check existence
- Advanced grouping

## Testing Your Code
Test each menu option:

1. 2D Array: Should display seating chart, count seats, check availability
2. Jagged Array: Should show grades, averages, and top student
3. Stack: Should push actions then undo them in reverse order
4. Queue: Should process jobs in the order they were added
5. List: Should manage tasks (add, remove, insert, check)
6. Dictionary: Should manage contacts (add, lookup, update, remove)
7. LINQ: Should filter, sort, and analyze student data
8. Exit: Should exit the program cleanly

## Expamples of Expected Output
### 2D Array Output:
```
Theater Seating Chart:
  0 1 2 3 4 5 6 7
0 O O O X O O O O
1 O O O O O O O O
2 O O O O O X O O
3 O O O O O O O O
4 O O X O O O O O

Available seats: 37
Seat (3, 4) is available
```

### Stack Output:
```
User Actions:
Action: Type: Hello
Action: Type: World
...

--- Performing Undo Operations ---
Undoing: Type: Programming
Undoing: Type: C#
Undoing: Delete: World

Remaining undo actions: 2
Next undo would be: Type: World
```

### LINQ Output:
```
Honor Roll Students (GPA >= 3.5):
Alice - GPA: 3.8
Carol - GPA: 3.9
David - GPA: 3.5
Eve - GPA: 3.7

Top Student: Carol (GPA: 3.9)
Average GPA: 3.50
```

## Submission
Zip your **working** project, and make sure that you delete `/bin` and  `/obj` BEFORE you zip. Submit your zip file to the drop box on D2L by the specified due date.

> [!Warning]
> Failure to delete these files or submit a runnable application may result in a grade of 0.

## Hints
Here are some hints if you  get stuck.

- Remember `array.GetLength(0)` for rows and `array.GetLength(1)` for columns
- Always check that `Count > 0` before Pop/Dequeue
- Use `TryGetValue()` for safe lookups with Dictionaries
- You can chain LLINQ methods together (e.g., `.Where().Select().OrderBy().ToList()`
- TEST FREQUENTLY -- run your program after completing each method
    - Again, I'd recommend starting with the `LINQDemo` method to get rid of those errors, or at the very least, comment out the lines until you get there.

## Grading Rubric
The following rubric wil be used to assess this lab.

| Method | Points | Description |
|--------|--------|-------------|
| 2D Array | 10 | All TODOs completed, correct output |
| Jagged Array | 10 | Proper initialization and calculations |
| Stack | 10 | Push/Pop with proper checks |
| Queue | 10 | Enqueue/Dequeue with proper checks |
| List | 10 | Add, remove, insert, contains working |
| Dictionary | 15 | Add, lookup, update, remove working |
| LINQ | 25 | All 8 queries working correctly |
| Code Quality | 10 | Clean code, good variable names, comments |
| **Total** | **100** | |

