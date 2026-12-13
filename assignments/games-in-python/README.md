# 📘 Assignment: Hangman Game

## 🎯 Objective

Build the classic word-guessing game where players guess letters to reveal a hidden word before running out of attempts. This assignment practices string manipulation, loops, conditionals, and random selection.

## 📝 Tasks

### 🛠️ Select a Random Word

#### Description
Create a Python program that stores a list of words and randomly picks one each time a new game starts. The chosen word is the hidden word the player must guess.

#### Requirements
Completed program should:

- Store at least five words in a predefined list
- Randomly select one word from the list at the start of each game


### 🛠️ Accept Guesses and Show Progress

#### Description
Ask the player to guess one letter at a time and display the hidden word with unguessed letters replaced by underscores.

#### Requirements
Completed program should:

- Accept letter guesses from the player using `input()`
- Show the current progress of the word in `_ _ _` format, revealing letters that have been guessed

Example:

```text
Word: _ _ _ _ _
Guess a letter: p
Word: p _ _ _ _
```


### 🛠️ Track Attempts and End the Game

#### Description
Limit how many incorrect guesses the player can make, then end the game when the word is fully guessed or the attempts run out.

#### Requirements
Completed program should:

- Track the number of incorrect guesses remaining
- End the game when every letter in the word has been guessed
- End the game when no incorrect guesses remain
- Display a win message when the player guesses the word and a lose message (showing the word) when attempts are exhausted
