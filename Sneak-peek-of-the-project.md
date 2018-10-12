# Application of Q-Learning algorithm with E-greedy strategy in a fire evacuation for a simulated floor

### Short summary:
Python >3.0 code presented in self explicative jupyter notebook format of how to build and apply the Q-Learning (e-greedy) algorithm (Reinforcement Learning) to escape from a maze with fire and obstacles. The maze is a 2D list which simulates a grided floor. The learning time, for a 20x20 size and a range of 8 actions (directions), is approximately 4 minutes thanks to the hashed searching.

### Brief visual understanding:

**Basic information** to understand this example's content:

* Fire denoted as 'f' (static: it won't spread during the learning process of the agent)
* Obstacles represented as 'o'
* Gate, exit or goal of the floor written as 'X'
* The empty space is represented as '*'

* Actions: up, down, right, left, upleft, downleft, upright and downright

* Training starting from (1,1) which is zoomed in the left top corner
* 2099 steps for training process

**Input data** from which to learn (or technically said 'environment with its Markov's States'):

***
![](https://github.com/GGP00/Q-Learning-fire-evacuation-maze/blob/master/input.png)
***

**Output data** once learned and inferred the optimum escaping route, here is an example:

* EXIT 'X' REACHED:
* STARTING POINT: (1,1)
* INFERRED OPTIMAL ROUTE ('@'): [(2, 2), (3, 2), (4, 2), (5, 3), (6, 3), (7, 4), (8, 5), (9, 4), (10, 4), (11, 4), (12, 5), (13, 4), (14, 3), (15, 3), (16, 4), (17, 4), (18, 5), (19, 4)]

***
![](https://github.com/GGP00/Q-Learning-fire-evacuation-maze/blob/master/output.png)
***

