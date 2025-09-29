# Design Choices

At the very beginning of this project, we were working on the traditional way(heuristic search) to locate the target objects and plan the path to perform corresponding actions, but as cases significantly increased during development, we gradually realised it’s not possible to list everything up. Therefore, Instead of brutally exploiting the traditional heuristic search in every possible situation it may be facing and telling agents exactly what they need to do. Another three techniques(PDDL, MCST, Q-learning) were used in this case to mitigate the complexity of code implementation and introduced the adaptiveness to tolerate different cases. 

By comparing the performance and evaluating the complexity of code implementation. The final two agents built in our design were utilising approximately Q learning technique to make the best decision out of valid action’s q learning value(extracted features * weight), in which the action is evaluated afterwards by specified reward and updated the features weight for the next round action choosing, so it can actively learn every round from the environment during training. 



## General Comments

Why were the final agents using Q learning not PDDL?

During the implementation of PDDL, it did show that PDDL is able to efficiently decrease the workload since the only thing to do is describing the possible performed actions and what the problem is. But after it was done, we found that the problem is not the same as the one we did before. Instead of being static, the state in the pacman problem changes all the time, such as the unseen enemy locations, the state of ghost, the food locations, etc. Because of the unobservable and unpredictable states, it needs to update the problem at every step it takes, while PDDL is designated to a well defined or fully observable problem. Due to the uncertainty, we were getting into the same trouble as we did in heuristic search(unable to define every possible action), from our test result, it shows an inconsistency on the performance in dynamic environments as expected. 

Why Q learning not MCST? 

Due to the dynamic environment, we have to try methods that can really learn and adapt to the changing game states. In this case, we tried Q learning and MCST. Because of the feature of model-free and easy-to-implement, we finally choose Q learning as the main technique to approach. In fact, we did apply MCST, but due to the low complexity of the tree we built and incomplete tree & simulation policy, the performance didn't work too well. On estimation, it may take us too much time to be perfect. In contrast, the concise learning logic, implement friendly reward function and extracted feature on Q learning lead us to make this decision.


## Offence and Defense
For a detailed looking of the offence and defense feature we implement, please refer to Approach one page, since they are based on reward function and feature selection.


