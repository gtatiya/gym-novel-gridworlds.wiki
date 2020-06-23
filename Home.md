Welcome to the gym-novel-gridworlds wiki!

Gym Novel Gridworlds are environments for [OpenAI Gym](https://github.com/openai/gym).

# Environments

## NovelGridworld-v0

### Description:
The is a crafting table in the grid world. The goal is to get in front of the crafting table as soon as possible.

### Observation:
Type: Box(10) <br>
Lidar sensor: 5 beams at equally spaced angle (45 degree) in front of agent that looks for crafting table and wall.

### Actions:
Type: Discrete(2) <br>
forward, left, right

### Reward:
50 in front of crafting table, -1 otherwise

### Episode Termination:
In front of crafting table