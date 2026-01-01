# Week 5: Library Management System

A comprehensive Object-Oriented Programming (OOP) based library management system that demonstrates advanced Python concepts including classes, inheritance, encapsulation, and file persistence.

## Features

### Book Management
- Add new books with title, author, ISBN, and publication year
- Remove books (only if not currently borrowed)
- Search books by title, author, or ISBN
- View all books with their current status

### Member Management
- Register new library members
- Set maximum book limits per member
- View all registered members and their borrowed books

### Borrowing System
- Borrow books (with availability and member limit checks)
- Return books with overdue tracking
- Automatic due date calculation (14 days from borrow date)
- Overdue book detection and reporting

### Data Persistence
- JSON-based storage for books and members
- Automatic backup creation before data updates
- Safe loading with error handling for corrupted files

### Statistics & Reporting
- Library statistics (total/available books, members, overdue books)
- Overdue books report with days overdue
- Member borrowing history

## Project Structure

```
week5-library-system/
├── main.py                 # Main application entry point
├── requirements.txt        # Dependencies (none required)
├── README.md              # This file
├── library_system/        # Package directory
│   ├── __init__.py       # Package marker
│   ├── book.py           # Book class implementation
│   ├── member.py         # Member class implementation
│   └── library.py        # Library management class
├── data/                  # Data storage directory
│   ├── books.json        # Books data file
│   ├── members.json      # Members data file
│   └── backup/           # Automatic backups
└── tests/                 # Unit tests directory
    ├── test_book.py      # Book class tests
    ├── test_member.py    # Member class tests
    └── test_library.py   # Library class tests
```

## Classes Overview

### Book Class
- **Attributes**: title, author, isbn, year, available, borrowed_by, due_date
- **Methods**:
  - `check_out(member_id)`: Mark book as borrowed
  - `return_book()`: Mark book as returned
  - `is_overdue()`: Check if book is overdue
  - `days_overdue()`: Calculate overdue days
  - `to_dict()` / `from_dict()`: Serialization methods
  - `__str__()`: String representation

### Member Class
- **Attributes**: name, member_id, borrowed_books, max_books
- **Methods**:
  - `borrow_book(isbn)`: Add book to borrowed list
  - `return_book(isbn)`: Remove book from borrowed list
  - `can_borrow()`: Check if member can borrow more books
  - `to_dict()` / `from_dict()`: Serialization methods
  - `__str__()`: String representation

### Library Class
- **Attributes**: books (dict), members (dict), file paths
- **Methods**:
  - `add_book()`, `remove_book()`, `find_book()`
  - `register_member()`, `find_member()`
  - `borrow_book()`, `return_book()`
  - `search_books()`, `view_overdue_books()`
  - `statistics()`, `save_data()`, `load_data()`

## How to Run

1. **Navigate to the project directory:**
   ```bash
   cd week5-library-system
   ```

2. **Run the application:**
   ```bash
   python main.py
   ```

3. **Use the menu system:**
   - Choose options 1-11 to perform various operations
   - Option 0 to exit (automatically saves data)

## Installation & CLI

You can install this project locally and get a `library-system` command (requires Python and pip):

```bash
# from project root
pip install .
# then run
library-system
```

If you prefer to run without installing, run directly:

```bash
python main.py
```

## Git: Commit & Push

Run these commands locally to commit and push changes:

```bash
git add -A
git commit -m "Week5: library system — add Library, CLI, tests; fix Book/Member serialization"
git push origin main
```

If `main` is not your branch, replace it with your branch name.

## Sample Usage

### Adding a Book
```
Enter your choice (0-11): 1

ADD NEW BOOK
--------------------
Enter book title: Python Programming
Enter author name: John Smith
Enter ISBN: 978-0123456789
Enter publication year: 2023
✓ Book 'Python Programming' added successfully!
```

### Registering a Member
```
Enter your choice (0-11): 5

REGISTER NEW MEMBER
-------------------------
Enter member name: Alice Johnson
Enter member ID: ALICE001
Enter maximum books allowed (default 3): 5
✓ Member 'Alice Johnson' registered successfully!
```

### Borrowing a Book
```
Enter your choice (0-11): 7

BORROW BOOK
---------------
Enter member ID: ALICE001
Enter ISBN of book to borrow: 978-0123456789
✓ 'Python Programming' borrowed successfully by Alice Johnson!
Due date: 2024-01-15
```

## Data Files

- **books.json**: Stores all book information
- **members.json**: Stores all member information
- **backup/**: Contains timestamped backups created before data updates

## Error Handling

- Invalid input validation for all user inputs
- File corruption handling with fallback to empty data
- Business logic validation (e.g., can't borrow unavailable books)
- Safe encoding handling for Windows systems

## Testing

Unit tests are provided in the `tests/` directory:
- `test_book.py`: Tests Book class functionality
- `test_member.py`: Tests Member class functionality
- `test_library.py`: Tests Library class functionality

Run tests with:
```bash
python -m pytest tests/
```

## Requirements

- Python 3.6+
- No external dependencies (uses only standard library)

## Learning Objectives

This project demonstrates:
- Object-Oriented Programming concepts
- Class design and encapsulation
- File I/O with JSON
- Error handling and validation
- Menu-driven console applications
- Data persistence and backup systems
- Date/time manipulation
- Type hints and modern Python features