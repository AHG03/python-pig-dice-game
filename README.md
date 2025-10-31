-----

# 🐷 Pig Dice Game 🎲

A simple, two-player implementation of the classic dice game **Pig**, built to run directly in your terminal using Python.

-----

## 📝 Overview

**Pig** is a popular simple dice game where two players race to reach a target score (usually 100).

### How to Play

On a player's turn, they repeatedly roll a single six-sided die until one of the following occurs:

1.  **They roll a 1 ("Pig Out"):** The player scores nothing for that turn, and their turn immediately ends.
2.  **They choose to Hold:** The sum of all rolls for that turn is added to their total score, and their turn ends.

The first player to reach a score of **100 or more** wins the game.

-----

## 🚀 Getting Started

### Prerequisites

You only need **Python 3** installed on your system.

### Installation and Running

This project consists of a single file, `pig_dice.py`.

1.  **Clone the repository** (or simply download the file):

    ```bash
    git clone https://github.com/AHG03/Pig-Dice-Game-Python.git
    cd Pig-Dice-Game-Python
    ```

2.  **Run the game** from your terminal:

    ```bash
    python pig_dice.py
    ```

-----

## 🎮 Example Gameplay

The game manages two players, alternating turns and tracking their scores.

```
Player 1's turn
you rolled a 5
Roll again? (y/n): y
you rolled a 3
Roll again? (y/n): n

You scored 8 points this turn.
Current scores: Player 1: 8, Player 2: 0

Player 2's turn
you rolled a 1
You scored 0 points this turn.
Current scores: Player 1: 8, Player 2: 0
... (Game continues until a score of 100 is reached)
```

-----

## 🧠 Core Logic

The game logic is straightforward and built around two functions:

  * `roll_die()`: Returns a random integer between 1 and 6.
  * `play_turn(player_name)`: Manages the rolling loop, accumulating the `turn_score` until the player enters 'n' (hold) or rolls a 1 (pig out). It returns the final score for the turn (which is `0` if a 1 was rolled).
  * `main()`: Handles the game loop, alternating between the two players and checking for the winning condition (score $\ge 100$).

-----
