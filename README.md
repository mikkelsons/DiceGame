# DiceGame

A console-based Yahtzee-style dice game written in Java.

Players roll five dice, choose which ones to keep or re-roll, then score the result into one of the classic Yahtzee categories. The game is built on a small, reusable generic game framework (`Game`, `Player`, `GameAction`, `GameConsole`).

## Features

- Classic Yahtzee scoring categories:
  - Upper section: Aces, Twos, Threes, Fours, Fives, Sixes
  - Lower section: Three of a Kind, Four of a Kind, Full House (25), Small Straight (30), Large Straight (40), Five of a Kind / Yahtzee (50)
- Re-roll selected dice or all dice
- Score card tracking (each category can be used only once)
- Clean separation between the generic game engine and the dice-specific rules
- Simple text-based interface

## Requirements

- Java 17 or higher (uses `var`, text blocks, and other modern language features)
- Any IDE that can open an IntelliJ project (IntelliJ IDEA recommended)

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/mikkelsons/DiceGame.git
   cd DiceGame
   ```

2. Open the project in IntelliJ IDEA (it already contains the `.idea` folder and `Games.iml`).

3. Run the main class:
   - **Recommended entry point**: `dev.lpa.MainGame`
   - Alternative demo of the basic rolling loop: `dev.lpa.Main`

From the command line (after compiling):

```bash
# Compile
javac -d out src/dev/lpa/**/*.java src/dev/lpa/*.java

# Run the full game
java -cp out dev.lpa.MainGame
```

## Gameplay

1. Enter your name.
2. Choose **R** to roll the dice.
3. After each roll you can:
   - Press Enter to score the current dice
   - Type `ALL` to re-roll everything
   - Enter the face values you want to re-roll (space-separated), e.g. `2 4 4`
4. Choose an unused scoring category.
5. Repeat until all categories are filled (the game currently ends when the score card is complete).

## Project Structure

```
src/dev/lpa/
├── Main.java              # Early standalone rolling demo
├── MainGame.java          # Main entry point
├── dice/
│   ├── DiceGame.java      # Dice-specific Game implementation
│   ├── DicePlayer.java    # Player state, rolling, and scoring logic
│   └── ScoredItem.java    # Yahtzee categories and scoring rules
└── game/
    ├── Game.java          # Abstract generic game
    ├── GameAction.java    # Action record (key + prompt + behavior)
    ├── GameConsole.java   # Console UI / game loop
    └── Player.java        # Player interface
```

## Scoring Notes

- Upper section scores are simply `count × face value`.
- Three/Four of a Kind score the sum of all dice if the condition is met, otherwise 0.
- Full House, Small Straight, Large Straight, and Five of a Kind award fixed points when successful.
- Five of a Kind is also accepted as a Full House (matches common house rules).

## License

No license file is currently present. Add one if you intend to share or open-source the project.

---

*Built as a learning / practice project exploring generics, enums, functional interfaces, and clean separation of game engine vs. game rules.*
