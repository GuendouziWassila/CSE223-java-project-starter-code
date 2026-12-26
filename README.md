# Java Project Starter - CSE-223

Java starter code for **CSE-223 Advanced Programming Workshop – Spring 2027**.

This repository mirrors the organization and instructional level of the CSE222 Python project starter code. It provides the project structure and placeholders needed for students to build a small account-management application while keeping the implementation largely open-ended.

## Project Structure

```text
CSE223-java-project-starter-code/
├── .classpath
├── .project
├── README.md
├── src/
│   ├── Main.java
│   ├── application/
│   │   ├── README.md
│   │   └── AccountService.java
│   ├── data/
│   │   ├── README.md
│   │   └── AccountRepository.java
│   └── gui/
│       ├── README.md
│       ├── MainWindow.java
│       ├── LoginGui.java
│       └── AccountGui.java
└── bin/
```

## Project Organization

- **Data Layer** - Handles account storage and retrieval.
- **GUI Layer** - Handles the user interface and display.
- **Application Layer** - Handles core logic and business rules.

### Data Layer (`src/data/`)

Responsible for:

- Storing and retrieving account information
- File I/O operations
- Data persistence

Example implementation:

- Save accounts to a file
- Load accounts from storage
- Retrieve account data when needed

### GUI Layer (`src/gui/`)

Responsible for:

- Creating and managing windows
- Displaying user interface components
- Capturing user input
- Triggering business logic through buttons and events

Example implementation:

- Implement the main window with login and create-account buttons
- Implement the login window with username and password fields
- Implement the account creation window with validation feedback
- Connect GUI components to the application-layer classes

### Application Layer (`src/application/`)

Responsible for:

- Account creation logic
- Login verification
- Password validation
- Business-rule enforcement

Example implementation:

- Implement account creation logic, including validation and uniqueness checks
- Verify submitted login credentials
- Validate password strength (minimum 9 characters, uppercase, lowercase, and digit)
- Return appropriate feedback for business-logic errors

## Eclipse Setup

1. Open Eclipse.
2. Choose **File > Import > General > Existing Projects into Workspace**.
3. Select this repository directory.
4. Use `Main` as the entry point.

The project uses `src` as its source folder and `bin` as its output folder.

## Running from the Terminal

```bash
javac -d bin src/Main.java src/application/*.java src/data/*.java src/gui/*.java
java -cp bin Main
```
