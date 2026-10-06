# ARITHMIX

A math puzzle game where you arrange numbers into equation templates to hit target values.

## Play Now

🎮 **[Play ARITHMIX](https://mynumbers.onrender.com/static/game.html)** (the original)

A version of ARITHMIX also runs on MIT Learn: [learn.mit.edu/games/arithmix](https://learn.mit.edu/games/arithmix)

## Features

- **Practice Mode**: Solve puzzles at your own pace 
- **Rush Mode**: Race against the clock (3-min or 5-min challenges)
- **Progressive Difficulty**: Puzzles automatically increase in complexity as you advance

## How to Play

1. You're given a target number and an equation template with operators
2. Drag numbers from the bank into the empty slots
3. Make the equation equal the target number
4. In Rush Mode, solve as many as you can before time runs out!

## Local Development

```bash
# Install dependencies
pip install -r requirements.txt

# Run the app
uvicorn app.main:app --reload
