## QLearning class:

These explanations will provide a better diagram’s pseudo code
comprehension. Starting with the main ones:
* _**observe reward value**_: receives the grid’s symbol stepped on and gives its respective
reward. Its boolean’s value determinates the possible ending of the current episode.
* _**extract possible actions**_: actions along the grid are defined here. In this case as
spatial movements directions. If necessary they can be re-designed for other applica-
tions.
* _**choose action**_: this applies the E-greedy policy strategy when selecting the action
(exploration vs exploitation). It could be possible to be changed for further utilities,
for example, to Boltzmann’s strategy.
* _**learn**_: Bellman’s equation process. This function coordinates most of the previously
described ones and fills the q table attribute.
* _**infer path**_: deduction of the optimal policy from the q table with a given initial state
and maximum range of steps.
To continue with, the secondary functions used for sensibility analisys and visualization
purposes:
* _**visualize inferred path**_: string logged representation of the states resulted as opti-
mal policy.
* _**visualize max quality action**_: Seaborn and Matplotlib coloured representation of
the maximum quality value in each state.
* _**q_value_ascii_action**_: translates the resulted quality values into Unicode characters.
In the jupyter notebook practical example there can be found another plotted sensibility convergence function.
#### Learning process:
![](https://github.com/GGP00/Q-Learning-fire-evacuation-maze/blob/master/img/UML_learning.png) 


#### Inferring process:
![](https://github.com/GGP00/Q-Learning-fire-evacuation-maze/blob/master/img/UML_inferring.png) 
