# Library Management System & DDS Data Analysis

## 📌 Project Overview

This repository contains two main projects:

1. **Library Management System (LMS)** – Extension of Week 1 project.
2. **DDS Data Analysis** – SQL queries for consumables and devices.

---

## 1️⃣ Library Management System (LMS)

### Classes

- **User** (Parent Class)
  - **Librarian**
  - **Student**
- **Book**
- **DataBase**
- Additional classes can be added based on requirements.

---

### Librarian Functionalities

- Admin login
- Add Book (Updates inventory; one book at a time)
- Delete Book (Updates inventory)
- Check inventory
- Display issued books along with student details
- Add User (Save credentials)
- Delete User

---

### Student Functionalities

- Student login
- Borrow Book (Book count decreases by 1; max 3 books at a time)
- Return Book (Book count increases by 1; remove entry from issued books)
- Display book info
- Check books available in library

---

### Authentication

- Admin (Librarian) and Student credentials are stored in a table:
  - Table: `User` (ID, password, Role)

---

### Tables

| Table Name     | Columns                                          |
|----------------|-------------------------------------------------|
| Books          | ID, Author, Price, Publisher                    |
| User           | ID, Password, Role                              |
| Issued_Books   | Book ID, User ID, Issued Date                   |
| Inventory      | Book ID, Count                                  |

---

### Additional Functionality

- A student can borrow a maximum of **3 books at once**.
- Implemented by limiting entries in the `Issued_Books` table.

---

## 2️⃣ DDS Data Analysis (SQL)

### Tasks

1. **Database Creation**
   - Create a database using DDS data.
   - Tables: `Consumables`, `Devices`.

2. **Query 1: Count of Different Toners**
   ```sql
   SELECT make, COUNT(DISTINCT toner) AS toner_count
   FROM Consumables
   GROUP BY make;
