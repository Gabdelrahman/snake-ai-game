# Snake AI Game

A Python Snake game controlled by a simple Deep Q-Learning agent. The project uses **Pygame** for the game window and graphics, and **PyTorch** for the neural network that learns how to play Snake.

## Project Overview

The AI agent learns by playing the game repeatedly. At each step, it observes the current game state, chooses an action, receives a reward, and trains the model to make better decisions in future games.

The action space is:

```python
[1, 0, 0]  # go straight
[0, 1, 0]  # turn right
[0, 0, 1]  # turn left
```

The reward system is:

```text
+10  -> snake eats food
-10  -> snake dies or takes too long
0    -> normal move
```

## Project Files

```text
Snake-game/
├── agent.py      # Main training loop and AI agent logic
├── game.py       # Snake game environment using Pygame
├── model.py      # PyTorch neural network and Q-learning trainer
├── helper.py     # Training score plot helper
├── arial.ttf     # Font file used to display the score
└── README.md
```

## How the AI Works

### 1. Agent

The `Agent` class is responsible for:

- reading the current game state
- choosing an action
- storing experiences in memory
- training short memory after every move
- training long memory after each game

The state contains 11 values:

```text
danger straight
danger right
danger left
moving left
moving right
moving up
moving down
food left
food right
food up
food down
```

### 2. Game Environment

The `SnakeGameAI` class handles:

- creating the game window
- moving the snake
- placing food
- checking collisions
- calculating rewards
- returning the score and game-over status

### 3. Model

The model is a simple neural network:

```text
11 input values -> 256 hidden neurons -> 3 output values
```

The 3 outputs represent the predicted value of each possible move:

```text
go straight
turn right
turn left
```

The AI chooses the move with the highest predicted value, unless it is exploring random moves.

### 4. Training

Training uses Q-learning:

```text
new Q value = reward + gamma * max future Q value
```

The model is trained using:

- `torch.optim.Adam` as the optimizer
- `nn.MSELoss()` as the loss function
- short memory training after each move
- long memory training using saved experiences

## Requirements

You need Python installed. This project uses:

```text
pygame
numpy
torch
matplotlib
ipython
```

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY-NAME.git
cd YOUR-REPOSITORY-NAME
```

### 2. Create a virtual environment

On Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

On macOS/Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install pygame numpy torch matplotlib ipython
```

### 4. Run the AI

```bash
python agent.py
```

A Pygame window should open and the AI will start training by playing Snake.

## Important Font Note

The game loads the font with this line:

```python
font = pygame.font.Font('arial.ttf', 25)
```

So make sure the font file is named exactly:

```text
arial.ttf
```

and that it is in the same folder as `game.py`.

If you do not want to include a font file, you can change the font line in `game.py` to:

```python
font = pygame.font.SysFont('arial', 25)
```

## Saving the Model

The model has a `save()` method that saves trained weights into a folder called `model`.

The saved file path will be:

```text
model/model.pth
```

If you want the model to save when a new record is reached, make sure the save function is called with parentheses:

```python
agent.model.save()
```

not:

```python
agent.model.save
```

## Common Issues

### `ModuleNotFoundError: No module named 'torch'`

Install PyTorch inside your virtual environment:

```bash
python -m pip install torch
```

### `ModuleNotFoundError: No module named 'pygame'`

Install Pygame inside your virtual environment:

```bash
python -m pip install pygame
```

### Pygame closes or crashes unexpectedly

Try running from a normal terminal instead of IDLE or Jupyter. If you still have problems, Python 3.12 is often a stable choice for Pygame projects.

## Useful Git Commands

Initialize a Git repository:

```bash
git init
```

Add files:

```bash
git add .
```

Commit your project:

```bash
git commit -m "Initial Snake AI project"
```

Connect to GitHub:

```bash
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY-NAME.git
```

Push to GitHub:

```bash
git branch -M main
git push -u origin main
```

## License

You can add a license such as the MIT License if you want others to use or modify your project.
