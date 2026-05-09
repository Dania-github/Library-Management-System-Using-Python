# Library-Management-System-Using-Python
A simple console-based Library Management System built with Python using Object-Oriented Programming (OOP) concepts.
## Features
* Add new books
* View all books
* Search books by title
* Register new users
* Borrow books
* Return books
* View borrowed books
* Book quantity management
* Duplicate user and book ID validation
## Technologies Used
* Python 3
* Object-Oriented Programming (OOP)
### Project Structure
```
Library-Management-System/
│
├── main.py
├── README.md
```
## Classes Used
### Book
Handles:
* Book ID
* Title
* Author
* Quantity
* Book information display
### User
Handles:
* User registration
* Borrowed books
* Borrowing books
* Returning books
* Viewing borrowed books
### Library
Handles:
* Book storage
* User storage
* Searching books
* Adding books
* Adding users
### Main Menu
```
1. View all books
2. Add books
3. Search for a book by title
4. Borrow a book
5. Return a book
6. View borrowed books
7. Add new User
8. Exit
```
### How to run
1. Clone the repository
   ```
   t clone https://github.com/your-username/library-management-system.git
   ```
3. Navigate to the project folder
   ```
   cd library-management-system
   ```
5. Run the program
   ```
   python main.py
   ```
### Example Output

```
Welcome to Central Library Management System

1. View all books
2. Add books
3. Search for a book by title
4. Borrow a book
5. Return a book
6. View borrowed books
7. Add new User
8. Exit
```

## Concepts Practiced
* Classes and Objects
* Encapsulation
* Lists and Loops
* Conditional Statements
* Functions and Methods
* Input Handling
* Basic Data Validation
## Future Improvements
* Save data permanently using JSON or SQLite
* GUI version using Tkinter or PyQt
* Admin login system
* Due dates and fine calculation
* Book categories and filters
