After entering the senario number, the server sends a Jason file of details about this senario - the location of the vertices, edges and weights, the number of agents, the number of insects at any given moment at this stage and the initial location of the insects.
In order to reduce calculations during the game all the tracks and distances in the graph are kept in a data structure to allow quick retrieval of the data.

The next step is to build an **arena** object.
This class integrates all game data including the graph, agent lists and Pokemon and contains functions that help run the game.
A major function that the class contains (beyond the getters and setters used to retrieve up-to-date information during the game) is the updateEdge function.
When we catch a new insect from the server it comes with location only so we can find a path to which we need to translate this location to a particular edge in the graph, this function searches all edges until it finds an edge close enough (Epsilon = 0.0001) to the insect's location and associates this edge with the insect And so we know to look for a suitable route to it.

(In addition, the function builds the graphical interface and sends data to it, but I will expand on this later.)
Next the function places the agents near the insects with the highest value.

![](https://media.giphy.com/media/Up8AgrlWr6q5WaYufh/giphy.gif)


