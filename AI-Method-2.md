# AI Method 2 - PDDL

# Table of Contents
- [Governing Strategy Tree](#governing-strategy-tree)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Governing Strategy Tree  
![18OSKFAB8V`MR~PJCDFD5T5](https://github.com/COMP90054-2023s2/a3-team-123/assets/110367408/2d12c3d8-2c46-4094-9462-de8b35b39fcb)

### Motivation  
The motivation for using PDDL in the Pac-Man contest project is to introduce a formal and structured approach to defining the problem domain and generating optimal solutions. PDDL is motivated by:

1. Problem Formalization: PDDL allows for the precise formalization of the Pac-Man game's rules, constraints, and objectives, making it easier for AI planners to understand and solve complex game scenarios.

2. Efficiency: It provides an efficient way to find optimal or near-optimal strategies for Pac-Man, thus enhancing the competitiveness of participants in the contest.

3. Fair Comparison: By using a standardized language like PDDL, contest participants can compare their strategies more objectively, allowing for a level playing field.

[Back to top](#table-of-contents)

### Application  
The application of PDDL in the Pac-Man contest project is focused on developing AI agents capable of making intelligent decisions in the context of the Pac-Man game:

1. Pathfinding:

PDDL is applied to find optimal paths for Pac-Man through mazes while avoiding ghosts.
It helps Pac-Man choose the best route to collect all the pellets efficiently.

2. Strategy Planning:
PDDL enables the formulation of strategic plans for Pac-Man, considering game dynamics, ghost behavior, and power pills.
This includes deciding when to go on the offensive to consume ghosts and when to play defensively.

3. Decision-Making:
PDDL is used for real-time decision-making by Pac-Man agents.
It helps in determining actions like movement, eating pellets, and pursuing ghosts.
[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  

1. Optimized Gameplay:
PDDL allows for the development of AI agents that can play Pac-Man optimally, maximizing their score and chances of winning.

2. Fair Competition:
The use of PDDL in the contest ensures fair competition by standardizing the problem representation and evaluation criteria.

3. Learning Opportunities:
Contest participants can enhance their AI planning and problem-solving skills by working on the Pac-Man project.
#### *Disadvantages*

1. Learning Curve:
Developing PDDL representations can be complex, requiring contestants to invest time and effort in understanding the language and game dynamics.

2. Limited to Deterministic Domains:
PDDL is primarily designed for deterministic planning, which may not fully capture the uncertain or stochastic aspects of the game.
[Back to top](#table-of-contents)

### Future improvements  

Future developments may involve extending PDDL to handle stochastic or uncertain game dynamics more effectively. Developing visualization tools that help contestants understand and debug their PDDL representations could make the contest more accessible. What's more, Combining PDDL with machine learning and reinforcement learning techniques to improve Pac-Man agents' adaptability to different game scenarios.
[Back to top](#table-of-contents)