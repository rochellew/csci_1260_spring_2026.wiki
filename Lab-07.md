# Lab 7: Exception Handling

> [!IMPORTANT] 
> **Exception Handling**
>
> Exception handling is an **intentional, deliberate process** not a safety net for hiding bugs.
> A well-placed `try/except` (or `try/catch`) answers a specific question: *"I know this particular operation can fail for a known reason; here is how I want to respond."* 
>
> Wrapping large blocks of code in a broad exception handler to silence errors is a code smell. It obscures real bugs, makes debugging harder, and gives users (and other developers...and future you) no useful feedback about what actually went wrong.
> Before you add a handler, ask yourself:
> - **What specific exception can this line raise?**
> - **Why is that a recoverable situation, not a bug?**
> - **What should the program do differently when it happens?**
>
> If you cannot answer those questions, the right fix is probably to correct the code, not to catch its errors.

## Overview

This lab uses a Stardew Valley–themed dataset to practice identifying and handling specific exception types. You will complete the same exercise in **two languages**: Python and C# (.NET).

Both programs read a JSON file of characters and their friendship heart counts, validate the data, and print a result. Each step can fail in a predictable, well-understood way. Yiour job is to handle those failures explicitly.

A **test copy** of the JSON file is provided in each project (`stardew_valley_friendship_test.json`). **Always make your test edits to the test copy**, not the original.

> [!NOTE]
> Download `exception_handling.zip`, a file containing both the Python directory and the Dotnet Console Application directory, from D2L to get started.

## Important: Read Every TODO

Each `TODO` comment contains two pieces of information:

1. **What to add**: the exact type of exception to catch and where to add the handler.
2. **How to trigger it**: a specific, reversible change to make to the test JSON file (or a variable) so you can verify your handler actually runs.

**Do not skip the trigger step.** Writing a handler you have never seen fire is guesswork. Trigger the error first so you see the raw unhandled output, then add the handler and confirm it produces the expected message instead.

Work through the TODOs **in order**. Each one builds on the context established by the previous one.

## Python: `python_errors/stardew_exceptions.py`

The file contains a single `try` block with a broad `except Exception` fallback at the bottom. Your task is to add **specific `except` clauses above** that fallback for each error type listed below.

<div align="center">

| TODO | Exception to catch | How to trigger |
|------|--------------------|----------------|
| 1 | `FileNotFoundError` | Change `FILE_PATH` to a filename that does not exist |
| 2 | `json.JSONDecodeError` | Introduce invalid JSON in the test file (e.g. remove a closing brace) |
| 3 | `KeyError` (top-level key) | Rename the `"characters"` key in the test file (e.g. to `"villagers"`) |
| 4 | `IndexError` | Set `CHARACTER_INDEX` to a value ≥ the number of characters (e.g. `99`) |
| 5 | `KeyError` (character field) | Remove or rename `"friendship_hearts"` on a character in the test file |
| 6 | `TypeError` | Change a `"friendship_hearts"` value to a string (e.g. `"eight"`) |
| 7 | `InvalidFriendshipHeartsError` | Set a `"friendship_hearts"` value below `0` or above `14` |
| 8 | `finally` block | No trigger needed — runs regardless of whether an exception was raised |

</div>

Each handler should print a clear, specific message. The existing broad `except Exception` at the bottom is intentional — leave it in place as a last-resort fallback after you have added all specific clauses.

## C#: `C# Exceptions/Program.cs`

The structure mirrors the Python file: a single `try` block with a broad `catch (Exception e)` fallback. Add **specific `catch` clauses above** that fallback for each error type below.

<div align="center">

| TODO | Exception to catch | How to trigger |
|------|--------------------|----------------|
| 1 | `FileNotFoundException` | Change `filePath` to a filename that does not exist |
| 2 | `JsonException` | Introduce invalid JSON in the test file |
| 3 | `KeyNotFoundException` (top-level key) | Rename the `"characters"` key in the test file |
| 4 | `IndexOutOfRangeException` | Set `characterIndex` to a value ≥ the number of characters (e.g. `99`) |
| 5 | `KeyNotFoundException` (character field) | Remove or rename `"friendship_hearts"` on a character in the test file |
| 6 | `InvalidOperationException` | Change a `"friendship_hearts"` value to a string (e.g. `"eight"`) |
| 7 | `InvalidFriendshipHeartsException` | Set a `"friendship_hearts"` value below `0` or above `14` |
| 8 | `finally` block | No trigger needed. Runs regardless of whether an exception was raised |

</div>

The `InvalidFriendshipHeartsException` class is already defined at the bottom of `Program.cs`. The broad `catch (Exception e)` fallback is intentionals o leave it in place.

## Tips

- **Reset the test JSON between steps.** After triggering and verifying each error, restore the file to valid JSON before moving on.
- Specific `catch`/`except` clauses must appear **before** the broad fallback — the runtime matches the first clause that fits.
- In C#, `KeyNotFoundException` is thrown by `GetProperty()` when a JSON key is missing. `InvalidOperationException` is thrown by `GetInt32()` when the value is not an integer.
- In Python, `type(e).__name__` and in C# `e.GetType().Name` both print the exception class name — useful for identifying unfamiliar exceptions before you know what to catch.

## Submission
> [!WARNING]
> Failure to follow these submission instructions will result in a severe grade reduction. 
> PLEASE READ.

Submit the file `last_first_lab_7.zip` file to the Lab 7 dropbox on D2L by the specified due date. Ensure that your submission meets the following criteria.

* **Delete the both `/bin/` AND `/debug/`** directories from the Dotnet project directory when you are ready to submit
    * Note that these directories are generated each time you run the Dotnet project -- delete them when you're done working on the lab
* Compress both the Dotnet project directory (`/C# Exceptions/`) AND the python directory (`/python_errors/`) to a `.zip` file named `last_first_lab_7.zip` where `last` and `first` are your last and first name, respectively 