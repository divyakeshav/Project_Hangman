# Project_Hangman

A console-based **Hangman** word-guessing game developed in **C** as the FOCP-I (C Programming) Mini Project.

## Team Members

| Name | Roll No. | GitHub Username |
|------|----------|-----------------|
| Divyansh Jain | 26CSU390 | carljhonsonk |
| Divya Keshav Vashisht | 26CSU389| divyakeshav |

## Description

The computer secretly picks a word from a predefined list. The player guesses one letter at a time and must find the complete word before running out of chances. Each wrong guess adds a part to the hangman drawing, and the player loses after 6 wrong attempts. The program is menu-driven and organised using user-defined functions.

## Features

- Menu-driven interface: Play Game, Instructions, Exit
- Secret word chosen randomly from a predefined list of 10 words
- Hidden letters shown as underscores (`_ _ _ _`)
- Correct guesses are revealed at every matching position
- Tracks wrong attempts and remaining chances
- ASCII hangman drawing that updates after every wrong guess
- Displays the guessed letters so far
- Input validation:
  - accepts only one letter at a time
  - rejects digits and symbols
  - repeated letters do not cost a chance
  - uppercase and lowercase letters are both accepted
- Clear win/loss message, with the correct word shown on a loss
- "Play again?" option after every game

## C Concepts Used

- **Strings** (`strlen`, `strcmp`, null terminator `'\0'`)
- **Character arrays**
- **Pointers**
- **Functions** (user-defined, with parameters and return values)
- **Random number generation** (`srand`, `rand`, `time`)

## How to Compile and Run

Make sure `gcc` is installed, then run these commands in the project folder.

**Compile:**
```bash
gcc -Wall -o hangman hangman.c
```

**Run (Linux / macOS):**
```bash
./hangman
```

**Run (Windows):**
```bash
hangman.exe
```

The program compiles with `-Wall` and produces no warnings.

## How to Play

1. Choose **1** from the main menu to start a game.
2. Type one letter and press Enter.
3. A correct letter is revealed everywhere it appears. A wrong letter costs one chance.
4. Win by completing the word. Lose if you make 6 wrong guesses.
5. After the game, type `y` to play again or `n` to return to the menu.

## Sample Output

```
=====================================
          H A N G M A N
      Word Guessing Game in C
=====================================

------------- MAIN MENU -------------
  1. Play Game
  2. Instructions
  3. Exit
-------------------------------------
Enter your choice:
```

More screenshots (menu, gameplay, result) are available in the [`screenshots/`](screenshots/) folder.

## Repository Structure

```
Project_Hangman/
├── hangman.c        # Source code
├── README.md        # Project overview (this file)
├── screenshots/     # Output screenshots (menu, gameplay, result)
└── docs/            # Completed Project Documentation Template
```
