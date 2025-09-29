# AI Method 3 - Monte Carlo Tree Search

Your notes about this part of the project, including acknowledgement, comments, strengths and limitations, etc.

# Table of Contents
- [Governing Strategy Tree](#governing-strategy-tree)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Governing Strategy Tree  
![image](https://github.com/COMP90054-2023s2/a3-team-123/assets/133039687/1c8be64d-b2ff-440f-a7d8-90f67c3968f6)
### Motivation  
The motivations of implementing Monte Carlo Tree Search to the Pac-man game are as following:
1. A Pac-Man game is played in a dynamic and complex environment with numerous possible states, as ghosts and Pac-Man move around the maze. MCTS can handle such environments effectively as it doesn't rely on a predefined game tree but builds one on-the-fly.
2. In Pac-Man, you don't have complete information about the ghost's movements or intentions. MCTS uses simulations to explore possible outcomes and by averaging over these simulations, it handles the uncertainty and inperfect information. Therefore robust decisions can be made when the agent is playing the game.
3. MCTS is highly adaptable and doesn't require a domain-specific evaluation function. It can learn from the environment and adapt to different strategies, which is vital in Pac-Man where strategies must change as the game progresses.
4. MCTS balances out exploration and exploitation very well by trying out different paths and focusing on promising ones. This balance is crucial in Pac-Man, where you need to explore potential escape routes while exploiting paths that seem safe.
5. Lastly, Pac-Man game only gives limited time to make decisions and since MCTS can be set with a time or iteration budget, it is very suitable for real-time games like Pac-Man.

[Back to top](#table-of-contents)

### Application  
In the implementation of MCTS, functions are designed correspondingly:
1. Simulation: In the simulation step, a node to simulate is provided as input by the 'select and expand' function. The simulation is then conducted at a preset depth within the tree. At each depth, the next action is randomly selected from all the legal actions available in the state and executed. After transitioning to the next state, the reward for the transition is calculated using the 'getReward' function. Finally, the total reward is computed using the following equation: total_reward = power(discount factor, depth) * reward.
2. Reward function: In the reward function, we break the problem into following parts:
   1. Reward = 0 for neutral transitions.
   1. Reward = diff*10 when this transition earns score and diff=score difference between states.
   1. Reward = 10 when pacman eats a food.
   1. Reward = -100 if pacman encounters a ghost after this transition.
   1. Reward = -(20 + 10 * myNextState.numCarrying) if our agent is eaten by an enemy while carrying food.
   1. Reward = (20 + 10 * myCurrentState.numCarrying) if our agent eat an enemy while carrying food.
3. A node class is created separately including attibutes of a node like legal actions, actions, parent, children, value and visited. It also has a method to expand a node to its child and it checks if the node is the root(used for back propagation)
4. Tree Policy: The tree policy dictates how nodes in the search tree are selected and expanded during the MCTS algorithm. In this project, it includes the select and expand function of the node. The function checks if a node is fully expanded using the fullly_expand function and if not, expand a unperformed action be randoming the difference between legal actions and performed actions. If it is fully expanded, choose a child and set it as the current node, then repeat above select and expand steps.
5. Simulation Policy: The simulation policy determines how the agent chooses actions during the simulation phase. In this MCTS project, the simulation policy is implicit in the simulate_value method. It selects random actions and accumulates rewards to estimate the expected reward from a given state, using total_reward = power(discount factor, depth) * reward. Steps are described in 1. The simulation policy aims to mimic the agent's behavior when the future is uncertain, and there is no perfect information available.
6. Number of Iterations per Move: The maximum number of iterations is controlled by the iteration_times_limit parameter and the total_time_limit parameter which indicates the total number count of moves and the total time cost correspondingly. This parameter limits the number of iterations MCTS performs to choose the best action and it is determined by the user. The iteration loop contains slect and expand, simulation and back propagation.
7. The problem is modelled as two agents deciding each move based on the reward policy along a Monte Carlo Tree. The goal is to transfer more food and score more points to win.

[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  
MCTS is good for Pac-man because it can handle dynamic and complex environment with numerous possible states effectively. It doesn't rely on a predefined game tree but builds one on-the-fly. Also, it can learn from the environment and adapt to different strategies and it can be set with a time or iteration budget.

#### *Disadvantages*
The implementation is harder compares to PDDL and Approximate-Q Learning in this Pac-man game since it does not have many cases and features to consider. A good PDDL design needs to identify a good number of cases and a good Approximate-Q Learning needs to find good weights and features. Whereas, a MCTS needs to design Tree Policy, Simulation Policy and iteration moves no matter how complicated the problem is. Also a good reward function need to be defined as reward is key to find best child for a node(i.e. the next best move). Also a MCTS needs to simulate before every move and determine clearly what is the best action based on rewards in every step(who/where/how) of Pac-man which makes it more complicated.

[Back to top](#table-of-contents)

### Future improvements  
1. Customize two agents on the team to have different functions: attack and defend, by overwrting the MCTS base agent. The attacking agent calculates the distance between it and the enemy, focuses on crossing the boarder, eating the closest food, avoiding ghost and bringing food back. While the defender also calculates the distance between it and the enemy. It prefers to stay on the starting side, chase and eat enemy pac-man.
2. Set a good reward function for both attacker and defender. For attacker, award more for eating food and moving away from enemies, penalize more when it is eaten while carrying many food. For defender, award more for moving close to enemies and eat an enemy with more food, penalize more when it stops or moving away from enemies.
3. Record previous expanded trees in an external file. Load it when initializing node in a given gameState if needed.

[Back to top](#table-of-contents)