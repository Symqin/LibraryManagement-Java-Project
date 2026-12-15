# Library Management System (Java Swing + MySQL)

![Java](https://img.shields.io/badge/Java-Swing-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL%20(JDBC)-4479A1?style=flat-square&logo=mysql&logoColor=white)

A desktop **Library Management System** built with **Java Swing** and **MySQL (JDBC)** as a final exam project (*UAS Pemrograman Lanjut*). It provides separate interfaces for **Admins** and **Users** to manage books and borrowing history.

## Features

- **Role-Based Login (`LoginGUI.java`):** Authenticates users and routes them to either the Admin or User dashboard.
- **Admin Dashboard (`AdminGUI.java`):** Manage book inventory, search books, and view borrowing history in interactive `JTable` views.
- **User Dashboard (`UserGUI.java`):** Browse available books, borrow/return books, and track borrowing status.
- **MySQL Persistence (`Library.java`, `Book.java`):** Stores and retrieves book and transaction records via JDBC (`com.mysql.cj.jdbc.Driver`).

## Project Structure

```text
Librrary/
├── PL.iml
└── src/
    ├── Main.java            # Application entry point
    ├── LoginGUI.java        # Login window
    ├── AdminGUI.java        # Admin management GUI
    ├── UserGUI.java         # Member/User GUI
    ├── Book.java            # Book model
    ├── Library.java         # JDBC database operations
    └── TestConnection.java  # MySQL connection test utility
```

## Getting Started

1. Install **JDK 17+**, **MySQL Server**, and **MySQL Connector/J** JDBC driver.
2. Create a MySQL database named `library_db` (default credentials configured in `Librrary/src/Library.java`: `root` / empty password, port `3306`).
3. Open the `Librrary/` folder in IntelliJ IDEA, add the MySQL Connector/J `.jar` to project dependencies, and run `Main.java`.
