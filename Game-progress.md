This stage is the main stage in the game where we will schedule the sleeping times of the threads, set a follow-up target for each agent according to the nearest insect or catch an insect if its current location is the vertex of the insect's source

## Set Dt
In order to save on moving actions we analyzed the distances and timings in order to allow agents on the one hand to move freely, save moving and of course not to skip insects.
#### Algorithm: 
The function checks if there is an agent that is in the process of catching an insect (by checking the variable GoingToEat) if there is no such function will set a default sleep time.
If there is an agent who is tired of being caught (and we want to reduce the sleeping time to allow him to catch the insect and not skip it).
 the function calculates based on his speed and distance from the insect what the most effective sleeping time is so he can catch the Pokemon and save moves.



## Choosing the next node
Each move action the function **"move agent"** start working. this function (combined with the nextNode function) divides the insects between the agents.
For any agent that is not in motion (is on a vertex) the function causes it to chase the insect closest only if there is no other agent chasing it - in order to prevent 2 agents (or more) from running after the same insect.
 All this when the agent is not in close proximity to the insect.
When an agent is on the source vertex of the insect the function will send it to go over the edge on which the insect is towards its Dest vertex.
The function updates all relevant variables (SrcList, GoingToEat, Ect ').



![](https://github.com/hananell123/ex2/blob/master/src/gameClient/Graphic/screen.jpg)