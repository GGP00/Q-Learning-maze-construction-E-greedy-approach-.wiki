# General Q-Learning theory idea:
![](https://github.com/GGP00/Q-Learning-fire-evacuation-maze/blob/master/img/AI.png)

Non technical explanation of the learning process with a simile: 
> _Let's imagine a man (**agent**) lost in the jungle (**environment**). In order to survive the man (by means of his **actions**) decides to **explore** his surroundings as **trial and error** in search of feeding resources (**rewards**). As the man walks through the jungle and generates experience (**Bellman's equation**), he learns from his mistakes how to avoid dangers (**negative rewards**) and learns from his success: finding food (**positive reward**). As a rational being, he starts to **exploit** that knowledge (**Q-table**), that is, he utilizes the best way of survive in the jungle (**optimal policy**) in order to maximize its benefits (maximize the environment's reward: **optimization's problem**)._

Q-Learning is a Reinforcement Learning algorithm. Therefore, it follows the same structure:
![](https://github.com/GGP00/Q-Learning-fire-evacuation-maze/blob/master/img/RL.png)

 First the environment receives an external status and hands it to the agent. Then the agent provides a certain action (denoted as **a**) to the environment and computes its next state. Finally, the environment collects the
 information associated with that state, and gives back to the agent the current achieved state and its related reward (referred to as **s** and **r** respectively). 

* The environment is composed of several states that fit the **Markov Decision Process** framework:
![](https://github.com/GGP00/Q-Learning-fire-evacuation-maze/blob/master/img/MDP.png)
 The action is the trigger that leads to the next state. That is to say, the transition between states will depend both on the current state and on the actions allowed. 

* The state-action value function: **Q(s; a)** recieves the current agent's state and a certain action about to take. Its output is known as quality value, as it measures the quality or convenience
that the chosen action implies to the agent in its state when solving the problem. It is equal
to the summation of the inmediate state reward and the discounted optimal state-value
function of the next state, where the input action leads to.
![](https://github.com/GGP00/Q-Learning-fire-evacuation-maze/blob/master/img/qfunction.png) 

* The agent is the algorithm itself which uses its learning skills (through **Bellman's equation**):
***
![](https://github.com/GGP00/Q-Learning-fire-evacuation-maze/blob/master/img/Bellman.png) 
***
 Before starting the explanation of equation, let's clarify the used notation **n**, **p** and
 **o** sub symbol's mean as _new_, _previous_ and _observed_ respectively. To begin with, all the
 **Q(s; a)** pairs are initialized to the same neutral value in order to build a fair and accurate
 quality value distribution of the environment. The left side of the equation represents the
 pair state-action Q function **Qn(s; a)** that is going to be updated. This value is equal to
 the summation of the previous stored same state-action Q function pair **Qp(s; a)** and the
 observation of the next state's **Qo(s; a)**. In order to optimize the learning, **Qp(s; a)** will
 be given more weight as the agent accumulates more experience. For this purpose it will be
 multiplied by the **1-_alpha_** factor, where **_alpha_** is called learning rate. In the other hand, **Qo(s; a)**
 will have less relevance as the agent knows more about the environment. After each sample
 finishes, **Qn(s; a)** happens to be **Qp(s; a)** and the process is repeated several times until
 the **Q(s; a)** of that pair state-action converges to the value which most truly represent its
 suitability.

### 'Know-how' of the learning code:
The following figure shows a UML secuence diagram of the E_greedy_Q_Learning_general_application.py file:
![](https://github.com/GGP00/Q-Learning-fire-evacuation-maze/blob/master/img/UML.png) 



# Application of Q-Learning algorithm with E-greedy strategy in a fire evacuation for a simulated floor
## (example's results)
### Short summary
The maze is a 2D list which simulates a grided burning room surrounded by walls and spread obstacles. The agent must reach the exit gate 'x' avoiding the fire and the obstacles through the shortest path. The learning time, for a 20x20 size (**400 states**) and a range of **8 actions** (directions), is approximately **4 minutes** thanks to the hashed searching.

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
![](https://github.com/GGP00/Q-Learning-fire-evacuation-maze/blob/master/img/input.png)
***

**Output data** once learned and inferred the optimum escaping route: EXIT 'X' REACHED!!

* Sample starting point: (1,1)
* INFERRED OPTIMAL ROUTE ('@'): [(2, 2), (3, 2), (4, 2), (5, 3), (6, 3), (7, 4), (8, 5), (9, 4), (10, 4), (11, 4), (12, 5), (13, 4), (14, 3), (15, 3), (16, 4), (17, 4), (18, 5), (19, 4)]

***
![](https://github.com/GGP00/Q-Learning-fire-evacuation-maze/blob/master/img/output.png)
***
