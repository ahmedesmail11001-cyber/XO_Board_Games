## Course information

- **Course:** CS213 Object Oriented Programming (Programming II)
- **Faculty:** Computing and Artificial Intelligence, Cairo University
- **Instructor:** Dr. Mohammad El-Ramly

# CS213 Assignment 3 - Board Game Application

A suite of Tic-Tac-Toe variants written in **C++17** on top of a small object-oriented board game framework (`BoardGame_Framework.h`).
The same game logic runs in a **console menu** and in a **Qt GUI** ("Titan Grid"), without changing a single line of the framework.

> Cairo University, Faculty of Computing and Artificial Intelligence
> CS213: Object Oriented Programming, Assignment 3 (2026-2027, First Semester)

---

## Table of contents

- [Features](#features)
- [Games](#games)
- [How the framework works](#how-the-framework-works)
- [Project structure](#project-structure)
- [Build and run](#build-and-run)
- [How to play](#how-to-play)
- [Screenshots](#screenshots)
- [Team](#team)
- [Course information](#course-information)

---

## Features

- One menu to choose from all the games.
- Three player types for every game: **Human**, **Random computer** and **Smart AI** (minimax) where the game provides one.
- Clean separation of rules, players, display and turn control (Open/Closed Principle).


## Games

| # | Game | Short rules |
|---|------|-------------|
| 1 | Numerical Tic-Tac-Toe | 3x3. Player 1 uses odd numbers, Player 2 uses even numbers, each number once. A line that sums to 15 wins. |
| 2 | Memory Tic-Tac-Toe | 3x3. Marks are hidden as soon as they are placed. First to align three hidden marks wins. |
| 3 | SUS | 3x3. Place S or U and score a point for every S-U-S sequence. Most points when the board is full wins. |
| 4 | 5x5 Tic-Tac-Toe | 5x5. 24 moves in total. The player with the most three-in-a-row sequences wins. |
| 5 | Misere Tic-Tac-Toe | 3x3. Completing a line of three of your own marks **loses**. |
| 6 | Diamond Tic-Tac-Toe | Diamond-shaped board. Win by completing a line of three and a line of four in different directions. |
| 7 | 4x4 Tic-Tac-Toe | 4x4, four tokens each. Move one token one step (horizontal or vertical) per turn. First to align three wins. |
| 8 | Pyramid Tic-Tac-Toe | Pyramid board with rows of 1, 3 and 5 squares. First to align three marks wins. |
| 9 |	Numerical Tic-Tac-Toe	3x3| Player 1 uses odd numbers, Player 2 uses even numbers, each number once. A line that sums to 15 wins. |
| 10 | Obstacles Tic-Tac-Toe	6x6 | Two random obstacles are added after every round and cannot be used. First to align four marks wins. |
| 13 | Memory Tic-Tac-Toe	3x3 | Marks are hidden as soon as they are placed. First to align three hidden marks wins. |


Games planned for the GUI menu (see the Figma prototype): Four-in-a-row, Word Tic-Tac-Toe and Obstacles Tic-Tac-Toe.

## How the framework works

All classes are in the `bgf` namespace and are templated on the cell type `T`.

| Class | Responsibility |
|-------|----------------|
| `Move<T>` | A move: target cell `(x, y)`, the symbol, and an optional origin `(from_x, from_y)` for games where tokens are moved. |
| `Board<T>` | Abstract base class. Holds the grid and the rules: `update_board`, `is_win`, `is_lose`, `is_draw`, plus optional `undo_move`, `clone`, `get_valid_moves` and `get_display_matrix`. |
| `Player<T>` | Base class for every player. Subclasses override `choose_move()`. |
| `RandomPlayer<T>` | Ready-made computer player. Works for any board that implements `get_valid_moves`. |
| `UI<T>` / `ConsoleUI<T>` | Input and output kept separate from the rules. The GUI skips `ConsoleUI`. |
| `GameEngine<T>` | Turn taking and win/lose/draw checks. Console mode uses `run()`. GUI mode uses `submit_move()` and `step_ai()`. |

Each game extends the framework by inheritance only:

```
bgf::Board<char>    ->  <Game>Board
bgf::Player<char>   ->  <Game>MinimaxPlayer   (Smart AI)
bgf::ConsoleUI<char> -> <Game>ConsoleUI       (console only)
```

## Build and run

### Requirements

- A C++17 compiler (GCC / MinGW, Clang or MSVC)
- CMake 3.16 or newer



## How to play

### Console

1. Run the program and pick a game from the menu (`0` exits).
2. Enter a name and choose the type for each player: Human, Random Computer or Smart AI.
3. Moves are typed as **row column**, counted from 0. Example: `1 2` is the second row, third column.
4. In **4x4 Tic-Tac-Toe** you type the token position first, then the destination square.
5. In **Numerical Tic-Tac-Toe** you also choose the number to place.



## Team

Section **S15**

| Name | Individual games |
|------|------------------|
| Ahmed Magdy Mahmoud | 1. SUS, 2. Four-in-a-row |
| Abdulrahman Shawky Mahmoud | 3. 5x5 Tic-Tac-Toe, 4. Word Tic-Tac-Toe |
| Mahmoud Waleed Saad Ahmed | 5. Misere Tic-Tac-Toe, 6. Diamond Tic-Tac-Toe |
| Ahmed Ismail Omran Ali | 7. 4x4 Tic-Tac-Toe, 8. Pyramid Tic-Tac-Toe |

**Group games:** Numerical Tic-Tac-Toe, Obstacles Tic-Tac-Toe, Memory Tic-Tac-Toe.
