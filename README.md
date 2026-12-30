# The Maze That Fooled My Agent

**Deep Q-learning · Python · TensorFlow / Keras · Policy evaluation**

The first square I wanted to try was the one my agent kept getting wrong. I could watch the training win rate climb, reset the pirate to **(0, 0)**, and still watch it fail.

A training win rate tells me how often the agent won the episodes it played. My completion check asked a stricter question. Could the greedy policy reach the treasure from every valid start on this board?

[Explore the interactive case study](docs/index.html) · [Final reflection and screenshots](cs370finalproject2SolvedReflection%20%281%29.docx) · [Milestone notebook](Mubasher_Fatima_ProjectTwoMilestone%20%282%29.ipynb)

## What changed

The project supplied the maze, game rules and parts of the learning framework. I worked on the agent and its training loop. I used experience replay, epsilon-greedy exploration and a periodically synchronized target network. I also used a shortest-path warm start and deliberately included the failing corner in training.

For evaluation, the agent takes the highest-scoring legal action at each step. The check stops at the first failed start. I also ran the corner separately so its outcome was easy to inspect.

## What the evidence supports

| Record | Finding |
| --- | --- |
| Early notebook | A failed completion check and a partial log covering epochs 0–226 |
| Final reflection, first screenshot | The all-start completion check returned `True` |
| Final reflection, second screenshot | The agent reached the treasure from `(0, 0)` |
| Independent breadth-first search | The shortest corner route takes 24 moves. One such route matches the shaded cells. |

The screenshot cannot reveal repeated steps, so the agent’s exact move count remains unknown. All checks concern the same 8 × 8 board. Testing new layouts would be a separate experiment.

## Explore locally

Open `docs/index.html` in a browser. Choose any of 50 open starts or compare the shaded cells from the final screenshot with one shortest path. The search checks up, right, left and down in that order to break ties. Scrub the chart to inspect the 227 original milestone entries.

The page computes routes without model weights. The final training notebook and checkpoint are unavailable, so the archived milestone cannot reproduce the final run.
