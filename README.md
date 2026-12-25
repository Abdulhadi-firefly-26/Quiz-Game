# Quiz Game

A console-based C++ quiz game featuring multiple subjects, difficulty levels, lifelines, scoring, and highscore tracking.

## Overview

The Quiz Game is an interactive terminal application where players can test their knowledge across various subjects. The game features:

- **Multiple subjects**: Science, Computer, Sports, History, and Logic
- **Difficulty levels**: Easy, Intermediate, and Advanced
- **Lifelines**: Skip, 50/50, Replace, and Extra Time
- **Scoring system**: Points for correct answers, negative marking for wrong answers, and bonus streaks
- **Highscore tracking**: Leaderboard to save and view top scores
- **Game logging**: Records player sessions with scores, correct/incorrect counts, and timestamps

## How to Play

1. **Start the game**: Run the executable and select "Quiz Now"
2. **Choose a subject**: Select from Science, Computer, Sports, History, or Logic
3. **Select difficulty**: Choose Easy, Intermediate, or Advanced (affects negative marking severity)
4. **Enter your name**: Your name will be recorded if you achieve a high score
5. **Answer questions**: You'll face 10 questions per game
   - Answer quickly (15-second limit per question)
   - Use lifelines strategically: Skip (once), 50/50 (once), Replace (once), Extra Time (once)
   - Correct answers earn 10 points + bonuses
   - Wrong answers incur negative marking (-2 to -5 points depending on difficulty)
6. **Review results**: At the end, you can view your performance, review incorrect answers, and check the highscore leaderboard

## Project Structure

```
Quiz-Game/
├── CMakeLists.txt     # Build configuration
├── .gitignore         # Git ignore rules
├── src/
│   └── main.cpp       # Main source code (≈847 lines)
├── txt_files/         # Question data files
│   ├── computer.txt   # 60 computer science questions
│   ├── history.txt    # 60 history questions
│   ├── logic.txt      # 60 logic puzzles
│   ├── quiz_log.txt   # Game session logs
│   ├── science.txt    # 60 science questions
│   ├── sports.txt     # 60 sports questions
│   └── high.txt       # Highscore data
└── build/             # Build output directory
```

### Question File Format

Each `.txt` file (except `high.txt`) follows this structure:

- Questions numbered 1-60
- Each question block: question text + 4 options + correct answer (1-4)
- Format: `question\noption1\noption2\noption3\noption4\ncorrect_answer\n`
- The last line of each file contains a single digit (the answer key for the last question)

Example from `science.txt`:
```
What is 5 * 6 ?
28
30
32
36
2
```

The final number (`2`) indicates the correct option is #2 (30).

`high.txt` format: 10 lines, each containing `score name` (e.g., `100 Alice`)

## Building and Running

### Prerequisites

- CMake (3.10 or later)
- C++ compiler supporting C++17 (GCC, Clang, or MSVC)

### Build Instructions

```bash
# From the project root directory
mkdir -p build
cd build
cmake ..
make
# Or simply: make
```

The executable `Quiz_Game` will be created in the `build/` directory.

### Running the Game

```bash
./Quiz_Game
```

## Features

### Gameplay Mechanics

- **10 questions per game**: Randomly selected from the chosen subject
- **Time limit**: 15 seconds per question (extra time lifeline adds 15 more seconds)
- **Negative marking**: Wrong answers deduct points based on difficulty:
  - Easy: -2 points
  - Intermediate: -3 points
  - Advanced: -5 points
- **Bonus system**:
  - +5 points for every 3 consecutive correct answers
  - +15 points for reaching 5+ consecutive correct answers (once per game)

### Lifelines

- **Skip**: Skip a question (use once per game)
- **50/50**: Remove two incorrect options (use once per game)
- **Replace**: Replace the current question with a new random one (use once per game)
- **Extra Time**: Add 15 seconds to the timer (use once per game)

### Highscore System

- Top 10 scores are saved in `txt_files/high.txt`
- Scores are sorted in descending order
- Your name is recorded if you make the top 10
- Access from the main menu option "View Highscore"

### Logging

- Each game session is logged to `txt_files/quiz_log.txt`
- Records: player name, score, correct/incorrect counts, and timestamp

## Controls

During gameplay:
- **1-4**: Select answer option
- **5**: Skip question (if available)
- **6**: Use 50/50 lifeline (if available)
- **7**: Use extra time (if available)
- **8**: Use Replace lifeline (if available)

## Customization

### Adding New Subjects

Create a new text file in `txt_files/` following the question format. Then the subject will appear in the subject selection menu.

### Modifying Difficulty

Edit the `difficulty()` function in `src/main.cpp` to change negative marking values or the difficulty-to-penalty mapping.

## Credits

Created as a C++ console application demonstrating:
- 4D array manipulation
- File I/O operations
- Random number generation
- Control structures
- Object-oriented concepts (functions, variables scope)

## License

This project is open source. Feel free to modify and distribute.