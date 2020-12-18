**the goal of the game**

This game consists of a game map (consisting of graphs' vertices and arcs), agents (Timon and Pumbaa), and victory points (insects). The object of the game is for the agents to collect as many victory points as possible in the given time.

**game logic**

For each scenario we get from the server a map (unknown), the amount of agents we can use, and the location of the victory points (also unknown).
 Our goal was to build an algorithm that would make agents capture as many points as possible in a given time in as few steps as possible.

The game uses a **runnable** interface every press **move** is performed step by step. 
When the game Thread is in sleep mode the agents continue to progress theoretically on the graph but do not exist in the game i.e. even if they pass a victory point they will not collect it. To do this we had to schedule the sleeping times so that they would save us moving commands but also allow the agents to collect the points.

In this section we will explain about the processing of information from the server and the construction of the stage, the algorithms we wrote to get the best results, and of course the graphical interface that allows us to see in real time the course of the game