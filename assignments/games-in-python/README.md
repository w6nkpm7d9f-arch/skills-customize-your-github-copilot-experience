# 📘 Assignment: Hangman Word-Guessing Game

## 🎯 Objective

Practice using strings, loops, conditionals, lists, and user input by building a playable Hangman word-guessing game.

## 📝 Tasks

### 🛠️ Choose a Secret Word

#### Description
Set up the game by choosing a word at random from a list of words.

#### Requirements
Completed program should:

- Store at least three possible words in a list.
- Use Python's `random` module to select one word for the game.
- Keep the selected word hidden until the game ends.


### 🛠️ Accept and Track Guesses

#### Description
Let the player guess letters and show which letters they have revealed so far.

#### Requirements
Completed program should:

- Display one underscore for each letter in the hidden word, revealing correctly guessed letters.
- Ask the player to enter one letter at a time.
- Track incorrect guesses, reduce the attempts remaining, and show how many attempts remain.
- Continue prompting while the player has attempts remaining and has not guessed the word.


### 🛠️ Finish the Game

#### Description
End the game when the player wins or runs out of attempts, and clearly share the result.

#### Requirements
Completed program should:

- End with a win when all letters in the word have been guessed.
- End with a loss when no attempts remain.
- Display a clear win or loss message and reveal the secret word when the game ends.
