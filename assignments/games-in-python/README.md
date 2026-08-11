
# 📘 Assignment: Hangman Game Challenge

## 🎯 Objective

Build a text-based Hangman game in Python that uses string operations, loops, conditionals, and user input to manage guesses and game state.

## 📝 Tasks

### 🛠️ Game Setup and Word Selection

#### Description
Create the initial game setup that selects a word, tracks guesses, and displays the masked word to the player.

#### Requirements
Completed program should:

- Define a list of possible secret words.
- Randomly select one word at the start of the game.
- Display the current word state using underscores for unknown letters.
- Show the number of remaining incorrect guesses.


### 🛠️ Guess Processing and Game Logic

#### Description
Implement the main game loop that accepts letter guesses, updates the game state, and checks for win/lose conditions.

#### Requirements
Completed program should:

- Accept single-letter guesses from the player.
- Update the displayed word state when a correct letter is guessed.
- Track incorrect guesses and reduce remaining attempts accordingly.
- End the game with a win message if the word is fully guessed.
- End the game with a lose message if the player runs out of attempts.
