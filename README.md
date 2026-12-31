# Tic-Tac-Toe in C++

A console-based Tic-Tac-Toe game for two players. The program offers a small menu, supports a five-round match, and declares the player who wins three rounds as the overall winner.

## Features

- Two-player local gameplay
- Player 1 chooses X or O
- 3x3 board displayed in the terminal
- Input for board slots 1-9
- Detection of wins and ties
- Five-round match with a three-round win requirement
- Rules and exit options from the main menu

## Prerequisites

- A C++ compiler (for example, GCC/G++ or MinGW on Windows)
- A terminal or command prompt

The implementation uses only the C++ standard library and has no third-party dependencies.

## Setup and Build

From the repository directory, compile the source file:

```sh
g++ -std=c++11 "dsa project.cpp" -o tic-tac-toe
```

On Windows, the resulting executable is usually named `tic-tac-toe.exe`. To use an explicit Windows executable name:

```powershell
g++ -std=c++11 "dsa project.cpp" -o tic-tac-toe.exe
```

## Usage

Run the compiled program:

```sh
./tic-tac-toe
```

On Windows PowerShell:

```powershell
.\tic-tac-toe.exe
```

Choose **1** to play or **2** to display the rules. Player 1 enters X or O, then each player takes turns selecting an empty slot from 1-9:

```text
 1 | 2 | 3
---|---|---
 4 | 5 | 6
---|---|---
 7 | 8 | 9
```

A player wins a round by placing their marker in all three cells of a row, column, or diagonal. A full board with no winner is a tie.

## Match Rules

- The match consists of up to five rounds.
- A player who wins three rounds wins the match immediately.
- If neither player reaches three wins, the player with more round wins is the match winner.
- If both players have the same number of round wins, the match is a tie.

## Example Gameplay

```text
=============================
      Tic-Tac-Toe Menu
=============================
1. Play Tic-Tac-Toe
2. Show Rules
3. Exit
Enter your choice: 1
Player 1, choose your marker (X or O): X
Round 1 begins!
 1 | 2 | 3
---|---|---
 4 | 5 | 6
---|---|---
 7 | 8 | 9
It's player 1's turn. Enter your slot: 1
 X | 2 | 3
...
Player 1 wins this round!
```

## Project Structure

```text
.
├── dsa project.cpp  # Game implementation and console menu
└── README.md
```

## Limitations

- The game is local and supports only two human players.
- There is no computer or AI opponent.
- Board moves require numeric input from 1-9.
- Player 1's marker selection is not validated to reject values other than X or O.
- The game does not persist match results between executions.
