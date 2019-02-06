## Q-Learning: 
[(In-depth spanish lang. explanation here)](https://medium.com/@guzman.gp/introducci%C3%B3n-al-aprendizaje-por-refuerzo-con-q-learning-47e3f7cd69b4)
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

**Q n (s, a) = (1 − α)Q p (s, a) + αQ o (s, a)**
**where**
**Q o (s, a) = r(s, a) + γ max**
**Q(s 0 , a 0 )**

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

## Exploration vs exploitation

Or in other words, what pattern does that **Q(s, a)** action’s sampling follow? The answer
to this question is easily explained with an ordinary simile. Let’s imagine a man lost in the
jungle. In order to survive the man decides to explore his surroundings in search of feeding
resources. As the man walks through the jungle and generates experience, he learns how to
avoid dangers while successfully finding food. As a rational being, he starts to exploit that
knowledge, that is, he utilizes the optimal policy in order to maximize the environment’s
reward. To sum up:
*  **Exploration**: random choice of any of all the possible actions **a** in state **s**.
*  **Exploitation**: choice of maximum **Q(s, a)** for all possible actions a in state **s**.

There are several strategies to distribute the occurrence proportion between these two
events. The choice among them depends on the problematic dealt with. The most commonly
used and one of the most efficient of them is the one applied in this project: **E-greedy**.

## E-greedy

In this approach, the epsilon factor behaves similarly to the learning rate. At the first
steps, the agent barely knows what to expect from the environment because of the lack of
experience. But unlike α, _epsilon_ acts as a probability. Its magnitude is directly proportional
to the occurrence of **Q(s, a)** exploitation’s method and consequently inversely proportional
to its complementary event: **Q(s, a)** exploration. In each state’s transition a random
probability sample **∈ [0, 1]** determines whether the factor **1 − _epsilon_** tilts the balance towards
the exploration as a random choice among actions or towards the exploitation, _epsilon_, by choosing
the maximum expected **Q(s, a)** pair. As the agent learns and gets more confident, _epsilon_
decreases.
The most commonly applied probability distribution starts at **_epsilon_ = 0.99** and at the start of
each episode it is reduced by a factor of **0.99 divided by the number of trials** (episodes),
until _epsilon_ reaches **0.1**. This non-zero range is necessary in case of non-static environments
where the exploration must never end, in order to keep adapting to certain possible changes.
