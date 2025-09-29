# AI Method 1 - approximate Q-learning

# Table of Contents
- [Governing Strategy Tree](#governing-strategy-tree)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Governing Strategy Tree  


![image](https://github.com/COMP90054-2023s2/a3-team-123/assets/79891192/418af2af-284f-4ed1-9003-43d3fd9d5fd0)


### Motivation  

The motivation of utilising q-learning as the ai technique is mainly due to the flexibility of its implementation, the logistic learning process and the adaptive capacity between different environments. With the incredible self-adaptive learning through the trade off between exploration and exploitation, it can almost fit in every case without specifying concrete rules. In the realm of the pacman game, the traditional way(heuristic algorithm) required to list up all the rules that perfectly cover all the cases to make the pacman perform the most optimal action, including the right timing to chase the intruder(enemy pacman), escape from the chase by enemy ghost, the perfect time to eat, carry food and return to boundary, etc… It’s nearly impossible to cover all of the cases that need to be properly handled manually. Therefore, an adaptive learning technique like q learning is involved in this case to learn the perfect timing of performing these actions from the rewards/punishment by continuously interacting with the system.

[Back to top](#table-of-contents)

### Application  

In an overview of my implementation, the pacman is powered by the q value obtained from the product of weight and extracted features, where all the valid action is evaluated. After the best action(highest q value) is selected, the weight is updated with the fine tuned value(acquired from the obtained reward processed in Bellman equation formula) and passed to the next round action choosing. To ensure exploration during training, the pacman is granted a 10% probability to make a random move. Instead of making the most optimal move, the random move made is a chance to explore another way out other than the one originally believed(gained most reward). By doing so, the pacman is given a potential possibility to find out a more optimal solution and may fix the imperfection of the reward and the weighting of features to some extent. In details, the feature is extracted from the closet food distance, the danger action(less than 1 step from ghost), the number of food has eaten, the own food remaining, opponent food remaining, number of food is carrying, the distance of the boundary, the distance of closet capsule and any other relevant features that may contribute to affect the action choosing. In terms of the reward policy, the pacman is reward on all the action made a positive direction to the victory of the game, such as eating a food, killed a enemy, eat a capsule while being chased by ghost, successfully carried foods to boundary. While also penalised if the action leads to lose the game, like getting eaten by ghost when carrying food(the more carries, the heavy published), walking towards ghost(pacman if being scared), own food is eaten by enemy pacman, enemy pacman successfully carried food to boundary(score up), enemy pacman ate a capsule while being chased and such. In order to perform well in as much cases as possible, both agents are trained on muti-layout to ensure the performance consistency. In terms of defense and offence functionality, both of agents are applied the same feature extraction and reward function, that is both of them will be focusing on locating food(offense), and potentially learned to eat enmemy when spotted their location to protect the food they are defending as specified in reward function(defence).

[Back to top](#table-of-contents)

### Trade-offs  

The most essential stuff that needs a well-rounded trade off in this case is the random rate. Since it controls the possibility of the pacman that is willing to take the risk exploring the potential better strategy. It can’t get either too big or small. A big random value tends to waste too much time on ineffective exploring, such as walking around back and forth at some point without doing anything helpful. This may end the situation as not having sufficient time to really exploit the effect of extracted features and fine tuning the weighting. Whereas, a way too small random value may result in the pacman getting stuck at a local optimal(not able to find better strategy and self-correct the error in feature extracting and reward). 

#### *Advantages*  

1. Easy to implement the code logic
One of the benefits by using this enforcement learning is easy to follow and understand the learning process. Q learning doesn't need to literally tell the pacman what/how/when to do(no need in the telling process). It only requires the user to extract the proper features and customise the reward function(only specify the result). Once you have done that, the only thing left is taking time to train the model until it generalises well at other instances(different situations).

2. Adaptability & learn from exploration
The main benefit of this technique is the adaptability and being able to learn from self-exploration. It is capable of performing well at any unknown scenario, no matter what situation it is facing. Whenever it gets touched with a new environment, it will interact with the system, exploring the way to tolerate the differences(e.g. Map, quantity of food, capsules, food locations, etc.), exploit the weight and features, gradually update the weight on reward to fit in this case and finally lead to an optimal solution if the feature and reward function is setted up properly.

#### *Disadvantages*

1. Scalability Issues
The main cons of q learning I found on investigation is vulnerable to scalability. If the size of the state changed to something really big or extremely small, it wouldn't work well as expected. In this case, it refers to the size of the map, the food/capsules available on the map, the location differences. One of these conditions changes, it counts towards different weights to find an optimal solution, such as the size difference in map may affect the weight of measuring the distance to take a food/capsule and such.

2. Hard to convergence
Another drawback that stops this technique from being perfect is hard to convergence. Due to the various complexity of the problem, it needs sufficient features and reward pairs to speed up the process of convergence when giving unseen cases and some features it doesn’t visit often during training. 

[Back to top](#table-of-contents)

### Future improvements  

In future improvement, I may focus on how to minimise the effect of differences to enhance the tolerance when it comes to various scalability. For instance, I may introduce a proportion value instead of the constant one, such as 30% (0.3)of the map wall length other than 10 steps away from the closest food, 80%(0.8) food left instead of 24 food remains, etc. Apart from that, I may further break the situations down in reward function and introduce a few more features that may be helpful to the action selection, like instead losing points if eaten by enemy ghost, may break it down to another situation where get points if enemy pacman is eating my food and needs to go back home to defence the food, etc.  

[Back to top](#table-of-contents)