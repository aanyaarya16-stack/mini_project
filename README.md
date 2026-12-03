# Memory Match – FOCP Mini Project

## Project title
**Memory Match: A Console-Based Card Matching Game in C**

## Team members
- Member 1: [Name] – [Roll Number]
- Member 2: [Name] – [Roll Number]
- Member 3: [Name] – [Roll Number]

> Replace the sample member slots above with your actual team details.

## Description
Memory Match is a console-based memory game developed in the C programming language. The game displays a 4 × 4 board containing eight pairs of matching letters. The player reveals two cards per turn by entering their row and column. If the letters match, they remain visible; otherwise, they are hidden again. The objective is to find all eight pairs in as few moves as possible.

## Features
- Menu-driven interface with Start Game, How to Play and Exit options.
- Random shuffling of the cards at the beginning of each game.
- 4 × 4 game board with eight matching pairs.
- Input validation for menu choices and card coordinates.
- Move counter and matched-pair progress.
- Play-again option after completing a game.
- User-defined functions for modular and readable code.

## Requirements
- GCC compiler (or another C compiler supporting C11).
- Windows, Linux or macOS terminal.

## Compile and run

### Linux / macOS
```bash
gcc -std=c11 -Wall -Wextra -pedantic memory_match.c -o memory_match
./memory_match
```

### Windows (MinGW)
```bash
gcc -std=c11 -Wall -Wextra -pedantic memory_match.c -o memory_match.exe
memory_match.exe
```

## Repository structure
```text
memory-match/
├── memory_match.c
├── README.md
├── screenshots/
│   ├── 01-menu.png
│   ├── 02-gameplay.png
│   └── 03-result.png
└── docs/
    └── Project_Documentation.docx
```

## Screenshots
The `screenshots/` folder contains illustrative console-output images for the menu, gameplay and result. Replace them with screenshots captured from the final compiled program if your faculty requires actual execution screenshots.

## Concepts used
- Variables, constants and data types
- One-dimensional and two-dimensional arrays
- Loops and conditional statements
- User-defined functions and function parameters
- Pointers for returning coordinate values
- Random number generation using `rand()`, `srand()` and `time()`
- Input handling using `fgets()` and `sscanf()`
- Preprocessor directives

## Repository link
[Paste your public GitHub repository URL here]

## Academic integrity
All team members should understand the code and be able to explain the program flow and C concepts during the viva. Commit work from each member's own GitHub account using meaningful commit messages.
