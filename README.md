# Pokémon Ga-Olé — Java Console Game

A text-based Pokémon catching and battling game for the terminal, written in Java to practise
object-oriented programming.

**Tech:** Java (OOP: classes, inheritance, collections, file I/O)

## Features

- **Player accounts:** register and log in with a username and password
- **Catch mode:** encounter wild Pokémon (Pikachu, Charmander, Bulbasaur, Squirtle and more) and throw Poké Balls to catch them
- **Trainer battles:** after a catch, a random trainer challenges you to a duel. A rock-paper-scissors round decides who attacks first, and damage uses a type chart (Fire, Water, Grass, Electric, Ground…)
- **Shop:** buy Poké Balls and Miracle Items (Miracle Heal, Miracle Boost, Miracle Catch) to use in battle
- **Scores and leaderboard:** points are saved to a text file and the top 5 players are shown

## Run it

Requires Java 17 or newer (the code uses `switch` arrow syntax).

```bash
cd pokemon_ga_ole
mkdir resources            # player data is saved to resources/player.txt
javac -d out pokemon_ga_ole/*.java
java -cp out pokemon_ga_ole.Main
```

Or open the `pokemon_ga_ole` folder in IntelliJ IDEA, Eclipse or VS Code and run `Main.java`.

## Project structure

| Class | Purpose |
|---|---|
| `Main` | Entry point |
| `Game` | Login menu, main menu, shop and game flow |
| `Battle`, `BattleSystemLogic` | Catching and battle logic |
| `Pokemon`, `FireType`, `WaterType`, `ElectricType`, `GroundType` | Pokémon and their types |
| `TypeChart` | Type effectiveness multipliers |
| `PokeBall`, `PokeBallType`, `MiracleItem` | Items |
| `Player`, `PlayerRecord`, `Score` | Player data and scoring |
| `Database` | Loads and saves players to `resources/player.txt` |
| `RockPaperScissors` | Decides who attacks first in a battle |
