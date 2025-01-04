# Snake Water Gun Wiki

Welcome to the **Snake Water Gun** Game wiki! This game is a Python-based variation of the classic ***Rock-Paper-Scissors*** game. This wiki provides a detailed overview of the project, including gameplay, rules, and setup instructions.


# Table of Contents

1. [Overview](#Overview)


2. [Gameplay Rules](#Gameplay-Rules)


3. [Features](#Features)


4. [Setup and Installation](#Setup-and-Installation)


5. [How the Game Works](#How-the-Game-Works)


6. [Code Walkthrough](#Code-Walkthrough)


7. [Contribution Guidelines](#Contribution-Guidelines)


8. [License](#License)

## Overview

The Snake Water Gun Game is a simple, text-based Python game that pits the player against a computer opponent. Each round, both the player and the computer choose between Snake 🐍, Water 💦, or Gun 🔫. After 10 turns, the program announces the overall winner.



## Gameplay Rules

1. Snake 🐍 beats Water 💦: Snake "drinks" Water.


2. Water 💦 beats Gun 🔫: Water "douses" the Gun.


3. Gun 🔫 beats Snake 🐍: Gun "shoots" the Snake.


4. If both the player and the computer choose the same item, the round is a draw.


5. After 10 rounds, the player or computer with the most points wins the game.



## Features

- Interactive gameplay with the computer.

- Real-time scoring after every turn.

- Fun, text-based experience.

- End-of-game result announcement.



## Setup and Installation

Follow these steps to play the Snake Water Gun Game:

1. **Clone the Repository**
Clone this project from GitHub using the following command:

```bash
git clone https://github.com/HarshKumarSaw/Snake-Water-Gun.git
```


2. **Run the Game**
Make sure Python is installed on your system. Run the game by executing:

```bash
cd Snake-Water-Gun
```

```bash
python snake_water_gun.py
```




## How the Game Works

1. At the start, the computer randomly selects **Snake**, **Water**, or **Gun**.


2. The player makes their choice by entering **S**, **W**, or **G**.


3. The game compares the player’s choice with the computer’s choice to determine the winner of each round:

- **Win:** The player gains +1 point.

- **Lose:** The computer gains +1 point.

- **Draw:** No points are awarded.



4. The game runs for 10 turns, after which the final scores are compared to declare the winner.




## Code Walkthrough

The game consists of the following main components:


**Global Variables**

- ***powers:*** List of game items (Snake, Water, Gun).

- ***turns:*** Number of rounds.

- ***player_point*** and ***computer_point***: Score trackers.


**Functions**

- ```choices()```: Handles the player's and computer's choices.

- ```win()```, ```lost()```, and ```draw()```: Handle the scoring and display results for each round.


**Game Loop**

- A while loop that runs for 10 turns.

- Handles invalid inputs and updates scores after each turn.


**Result Declaration**

- Compares the final scores and declares the winner or a draw.



## Contribution Guidelines

We welcome contributions to enhance the project! Follow these steps to contribute:

1. **Fork the Repository**: Click the "Fork" button on the GitHub page.


2. **Clone the Forked Repository**:

```bash
git clone https://github.com/your_username/Snake-Water-Gun.git
```

3. **Create a New Branch**:

```bash
git checkout -b feature-name
```

4. **Make Changes**: Add your features or fixes.


5. **Commit Changes**:

```bash
git commit -m "Add a new feature or fix"
```

6. **Push Changes**:

```bash
git push origin feature-name
```

7. **Create a Pull Request**: Submit your changes for review.



## License

This project is licensed under the GNU General Public License v3.0.
For more information, visit [GNU License](https://github.com/HarshKumarSaw/Snake-Water-Gun/blob/main/LICENSE).
