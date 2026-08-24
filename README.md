# C Contact Manager

A small command-line contact manager written in C. It supports adding, deleting,
searching, editing, displaying, and sorting contacts by name. Contact data is kept
in memory for the duration of the program.

## Project Structure

```text
.
├── Contact/
│   ├── contact.c      # Contact management implementation
│   ├── contact.h      # Data structures and function declarations
│   └── test.c         # Program entry point and menu
├── Contact.xcodeproj/ # Xcode project files
├── .gitignore
└── README.md
```

## Build and Run

### GCC or Clang

```bash
cc -std=c99 -Wall -Wextra -Wpedantic Contact/test.c Contact/contact.c -o contact-manager
./contact-manager
```

### Xcode

Open `Contact.xcodeproj`, select the `Contact` scheme, and run the project.

## Requirements

- A C99-compatible compiler
- GCC, Clang, or Xcode
