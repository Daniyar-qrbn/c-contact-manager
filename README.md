# C Contact Manager

A simple command-line contact management program written in C. It supports adding, deleting, searching, modifying, displaying, and sorting contacts by name.

## Project Structure

```text
.
├── Contact/
│   ├── contact.c      # Contact management implementation
│   ├── contact.h      # Data structures and function declarations
│   └── test.c         # Program entry point and menu
├── Contact.xcodeproj/      # Xcode project
└── README.md
```

## Build and Run

### GCC or Clang

```bash
cc Contact/test.c Contact/contact.c -o contact-manager
./contact-manager
```

### Xcode

Open `Contact.xcodeproj`, select the `Contact` scheme, and run the project.

## Requirements

- A C compiler with C99 support
- macOS with Xcode, or any platform with GCC/Clang

## License

This project is provided for learning and educational purposes.
