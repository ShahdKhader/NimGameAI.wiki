# Home
Welcome to the **NimGameAI** repository! This project is an implementation of the Nim game using JavaFX for the GUI and an AI opponent. The goal is to create an engaging and challenging game experience with a smart AI to play against. We offer two versions of the game: Donut and Stick.

# Getting Started
## Prerequisites
- Java JDK 11 or higher
- JavaFX SDK
- IDE with JavaFX support (e.g., IntelliJ IDEA, Eclipse)

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/ShahdKhader/NimGameAI.git
2. Open the project in your IDE.
3. Ensure that the JavaFX library is properly configured in your project settings.
4. Build and run the project.

# Game Versions
## Donut Version
In the Donut version, the game elements are represented as donuts. The rules remain the same as traditional Nim, but the visual representation adds a fun twist. Players take turns removing one or more donuts from a single row. The player forced to take the last donut loses.

## Stick Version
In the Stick version, the game follows the classic Nim setup with sticks. Players take turns removing one or more sticks from a single row. The player forced to take the last stick loses.

# Key Differences
- **Visual Representation**: The main difference is the visual representation of the game elements. Donut version uses donuts, while Stick version uses sticks.
- **User Experience**: The Donut version offers a playful and visually appealing experience, whereas the Stick version maintains the traditional look and feel of the Nim game.

# AI Strategy
The AI uses a combination of heuristic analysis and the minimax algorithm to decide the optimal move. The goal is to maximize its chances of winning by minimizing the possible winning chances of the opponent.

