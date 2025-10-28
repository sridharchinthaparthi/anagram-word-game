# Anagram Word Game 🔤

A fun and challenging word puzzle game where you unscramble letters to find all possible words! Test your vocabulary and word-finding skills.

## 🎯 Features

- **25+ scrambled words** to solve
- **Multiple valid answers** for each scramble
- **10 chances** to find all correct words
- **No duplicate guesses** - each word counts once
- **Instant feedback** on correct/incorrect guesses
- **Random word selection** for variety
- **Replay functionality** for endless fun
- **Hint system** - shows number of possible words

## 🚀 Try It Online

You can play this game online without installing anything:

[![Open in Replit](https://replit.com/badge/github/sridahrchinthaparthi/anagram-word-game)](https://replit.com/@sridahrchinthaparthi/anagram-word-game)

Or try it on:
- [Python Anywhere](https://www.pythonanywhere.com/)
- [Google Colab](https://colab.research.google.com/)
- [OnlineGDB](https://www.onlinegdb.com/anagram-word-game)

## 📋 Prerequisites

- Python 3.11 installed on your system

## 🔧 Installation

1. Clone the repository:
```bash
git clone https://github.com/sridahrchinthaparthi/anagram-word-game.git
```

2. Navigate to the project directory:
```bash
cd anagram-word-game
```

3. Run the game:
```bash
python anagram_game.py
```

## 🎮 How to Play

1. **Start the game** - A scrambled word appears
2. **Read the hint** - See how many valid words exist
3. **Make your guesses** - Unscramble the letters to form words
4. **Track your chances** - You have 10 attempts
5. **Win conditions**:
   - ✅ Find all possible words = **YOU WIN!** 🏆
   - ❌ Run out of chances = **GAME OVER**
6. **Play again** - Start a new round with a different word

## 📸 Example Gameplay

```
word is:  tca
possible words:  2
Guess the words
Enter your word: cat
cat is correct

Enter your word: act
act is correct
you won!!!  all the words are correct 🎉🥇

Do you want to play again? (y/n):
```

## 🎲 Word Categories

The game includes **25 scrambled words** with varying difficulty:

| Scrambled | Possible Words | Difficulty |
|-----------|----------------|------------|
| tca | cat, act | Easy |
| lpepa | apple | Easy |
| prsae | parse, spare, spear, pears | Hard |
| opst | post, spot, stop, tops, pots | Hard |
| draob | board, broad | Medium |

### Sample Words in Database:
- **Simple words**: cat, dog, red, fish
- **Medium words**: apple, piano, sheep, quick
- **Complex words**: parse, board, spare (multiple solutions)

## 💻 Code Structure

```python
import random

# Dictionary of scrambled words and their solutions
d = {
    "tca": ["cat", "act"],
    "lpepa": ["apple"],
    "prsae": ["parse", "spare", "spear", "pears"],
    # ... 25+ word pairs
}

def play(d):
    """Main game logic"""
    # Random word selection
    # Track user guesses
    # 10 chances to find all words
    # Win/lose detection
    # Replay functionality
```

## 🎯 Game Rules

### Objective
Unscramble the given letters to find **ALL** possible valid words.

### Rules
1. You have **10 chances** to guess
2. Each correct word can only be guessed **once**
3. Wrong guesses cost you one chance
4. Duplicate guesses cost you one chance
5. Find **all words** to win the game

### Scoring
- Find all words = **WIN** 🏆
- Run out of chances = **LOSE** 😒

## 🧩 Features Breakdown

- ✅ **Smart validation** - Prevents duplicate answers
- ✅ **Progress tracking** - Shows remaining chances
- ✅ **Hint system** - Tells you how many words to find
- ✅ **Case-insensitive** - Accepts uppercase or lowercase
- ✅ **Instant feedback** - Know immediately if you're right
- ✅ **Answer reveal** - Shows correct answers if you lose

## 🛠️ Future Enhancements

- [ ] Add difficulty levels (Easy, Medium, Hard)
- [ ] Implement scoring system based on word length
- [ ] Add timer for timed challenges
- [ ] Include word definitions after each correct guess
- [ ] Create GUI version using Tkinter
- [ ] Add multiplayer competitive mode
- [ ] Implement leaderboard system
- [ ] Add more word categories (animals, countries, etc.)
- [ ] Include letter shuffle/hint button
- [ ] Add daily challenge mode
- [ ] Implement achievements and badges
- [ ] Add sound effects for correct/incorrect guesses

## 📊 Statistics

- **Total scrambled words**: 25
- **Maximum possible answers per word**: 5
- **Shortest word**: 3 letters
- **Longest word**: 6 letters
- **Total unique solutions**: 50+

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/sridahrchinthaparthi/anagram-word-game/issues).

### Ways to Contribute:
- Add more scrambled words to the database
- Improve word validation logic
- Create difficulty levels
- Add new game modes
- Improve UI/UX

### Steps to Contribute:
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📧 Contact

**Sridhar Chinthaparthi**
- Email: sridhar.chinthaparthi@gmail.com
- GitHub: [@sridharchinthaparthi](https://github.com/sridharchinthaparthi)

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

## ⭐ Show your support

Give a ⭐️ if you enjoyed this word puzzle game!

---

**Happy Word Hunting! 🔤 Unleash your vocabulary! 📚**