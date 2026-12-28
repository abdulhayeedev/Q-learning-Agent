# Q-learning Agent: Windy Gridworld

Reinforcement learning on the classic Windy Gridworld problem. An agent learns the shortest path to a goal on a 10 x 7 grid where wind in some columns pushes it upwards, whatever move it chooses.

The code is in [`Windy_GridWorld_Sim-main/`](Windy_GridWorld_Sim-main/). It compares three algorithms:

- Q-learning
- SARSA
- Expected SARSA

Each algorithm is run over several trials and averaged, then the running average of cumulative reward is plotted so the three can be compared.

## What is in the folder

| File | What it does |
| --- | --- |
| `windy_gridworld.py` | The environment: states, actions, rewards and wind |
| `algorithms.py` | Q-learning, SARSA and Expected SARSA |
| `visualizations.py` | Reward plots and zoomed comparisons |
| `main.py` | Runs the simulation and creates the plots |

## Run it

```bash
cd Windy_GridWorld_Sim-main
pip install -r requirements.txt
python main.py
```

See the README inside the folder for the full environment details (grid, actions and wind strength per column). The folder also includes its own licence file.
