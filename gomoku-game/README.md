# Gomoku Game

A Java implementation of the classic Gomoku (Five in a Row) game with both GUI and CLI interfaces.

## Prerequisites

- Java 17 or higher
- Maven (downloaded automatically by running `download-maven.bat`)

## Setup

1. Run `download-maven.bat` to download and install Maven
2. Run `Gomoku-Game.bat` to start the game

## Running Tests

### Option 1: Using the batch file
```
run-tests.bat
```

### Option 2: Using Maven directly
```
tools\apache-maven-3.9.6\bin\mvn test
```

## Building the Project

To build a standalone JAR file with all dependencies:
```
tools\apache-maven-3.9.6\bin\mvn package
```

This will create two JAR files in the `target` directory:
- `gomoku-game-1.0-SNAPSHOT.jar` - The main JAR file
- `gomoku-game-1.0-SNAPSHOT-jar-with-dependencies.jar` - A standalone JAR with all dependencies included

## Running the Game

### Option 1: Using the batch file
```
run-game.bat
```

### Option 2: Using Java directly
```
java -jar target/gomoku-game-1.0-SNAPSHOT-jar-with-dependencies.jar gui
```

To run in CLI mode:
```
java -jar target/gomoku-game-1.0-SNAPSHOT-jar-with-dependencies.jar cli
```

## Game Features

- Human vs AI gameplay
- Save/load board states
- GUI and CLI interfaces
- Win detection
- Board editing capabilities

## How to Play

1. Run the game using `Gomoku-Game.bat` or `run-game.bat`
2. Choose between GUI and CLI modes
3. In GUI mode, click on the board to place your stones
4. In CLI mode, enter coordinates when prompted (e.g., "8 8" for row 8, column 8)

The first player to get five stones in a row (horizontally, vertically, or diagonally) wins!