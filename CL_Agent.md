### ## Important agent features are:
**Speed** - In order to schedule the moves, he must know the speed of each agent (or in our case, the average speed).

**Is available** - the agent's next target can only be calculated if he is currently on a vertex, for this we need to know if he is in motion or not.

**Current node** - what was the last vertex on which the agent was (important for calculating distances and routes at any given moment)

**Next node** - at any given moment, every agent must know where he is headed


