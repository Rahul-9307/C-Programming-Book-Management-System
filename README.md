
# 📚 Book Management System

### A menu-driven console application built with C

Manage book records with simple operations for adding, updating, searching, deleting, displaying, and sorting books.

![Language](https://img.shields.io/badge/Language-C-00599C?style=for-the-badge&logo=c)
![Application](https://img.shields.io/badge/Type-Console%20Application-2ea44f?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Academic%20%2F%20Learning-blueviolet?style=for-the-badge)

</div>

---

## 📌 About the Project

The **Book Management System** is a menu-driven C program that stores book information in an array of structures and lets the user manage those records through a console menu. It is designed to practise core C programming concepts through a practical, interactive project.

Each book record contains a book ID, book name, author name, price, and rating. The program supports up to 100 book records during a single execution.

## ✨ Features

| Feature | Description |
|---|---|
| ➕ Add books | Add multiple books at startup or add another book from the menu |
| ✏️ Update book | Update a book's price or rating using its Book ID |
| 📖 Display books | Display all stored book records |
| 🔎 Search book | Find a book by its Book ID |
| 🗑️ Delete book | Delete a book record using its Book ID |
| ↕️ Sort books | Sort records by Book ID, price, or rating |
| 🏆 Top 3 books | Display the top three books by price or rating |

## 🖥️ Sample Program Output

The screenshot below was captured from a run of this program using sample book records.

![Book Management System sample output](screenshots/book-management-output.png)

## 🧰 Concepts Used

- C structures (`struct`) to group book details
- Functions to divide the program into reusable operations
- Arrays to store up to 100 book records
- Pointers to pass the book array and total-book count to functions
- Loops and conditional statements for menu handling
- Linear search to find a book by ID
- Bubble sort to arrange book records

## 📂 Project Structure

```text
C-Programming-Book-Management-System/
├── main.c
├── README.md
└── screenshots/
    └── book-management-output.png
```


## 📝 Book Record Fields

| Field | C data type | Purpose |
|---|---|---|
| Book ID | `int` | Unique identifier entered for a book |
| Book Name | `char[20]` | Name/title of the book |
| Author Name | `char[20]` | Name of the author |
| Price | `float` | Book price |
| Rating | `float` | Book rating |

## ⚠️ Current Project Scope

- Book records are held in memory using a fixed-size array; they are not saved to a file or database.
- Records are cleared when the program exits.
- The program supports up to 100 books in one run.
- Searching and deleting are performed using Book ID.

## 👨‍💻 Author

**Rahul Patil**  
GitHub: [@Rahul-9307](https://github.com/Rahul-9307)

---

**Built as a hands-on project to practise C programming.**

</div>

