# Java Mini Project: Library Resource Manager

A menu-driven Java console application for managing university library resources and members.

## Problem statement

A university library manages textbooks, reference books, journals, magazines, e-books, and research publications. The application models library resources and supports tracking utilization, identifying overdue resources, calculating membership-wise fines, and introducing resource categories dynamically.

## Requirements

- JDK 8 or later
- No external libraries

## Build and run

From the repository root, compile the source files and start the application:

```bash
javac -d out src/*.java
java -cp out Main
```

## Features

- Abstract `LibraryResource` base class with book, periodical, and custom resource types
- Add resources and library members
- Borrow and return resources with due dates
- View overdue resources and membership-based fines
- Resource utilization and category reports
- Add new resource categories while the program is running

The application starts with sample resources and members for immediate testing.
