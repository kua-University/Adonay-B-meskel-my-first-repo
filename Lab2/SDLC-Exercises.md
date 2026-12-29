Topic 2: Software Development Life Cycle (SDLC) Tools 1. Introduction 

The Software Development Life Cycle (SDLC) is a structured process used to develop software systems. It includes planning, requirements analysis, design, implementation, testing, deployment, and maintenance.

2. UML Diagrams A. Use Case Diagram – Library Management System 

The Library Management System has two main actors:

Member: Can search for books, borrow books, and return books. Librarian: Can search the catalog and add new books. 

The use case diagram illustrates how these actors interact with the library system.

B. Class Diagram – To-Do List Application 

The application contains two main classes:

User

Attributes: id, name, email. Methods: addTask(), removeTask(). 

Task

Attributes: id, description, isCompleted. Method: markComplete(). 

A user can have multiple tasks, while each task belongs to one user.

C. Activity Diagram – User Login Process 

The login process follows these steps:

The user enters their username and password. The system validates the credentials. The system checks whether the credentials are valid. If valid, the user accesses the dashboard. If invalid, an error message is displayed. 3. Code Editors and Linters 

Code editors help developers write, edit, and manage source code.

Examples include:

Visual Studio Code Sublime Text 

Important features include syntax highlighting, autocomplete, debugging, and extensions.

A linter is a tool that examines source code to identify programming errors, potential bugs, and style problems.

Examples:

ESLint – JavaScript Pylint – Python Checkstyle – Java 4. JavaScript Code Refactoring 

Original code:

function sayhello(name){ console.log("hello"+ name) } 

Improved code:

function sayHello(name) { console.log("Hello, " + name); } 

The improved version uses consistent naming, indentation, spacing, and formatting.

5. Conclusion 

Through these exercises, I learned how SDLC supports software development, how UML diagrams represent software structures and processes, and how code editors and linters improve code quality.

