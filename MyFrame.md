In order to allow us to also watch during the game we implemented the graphical part with the help of a GUI where the interface consists of a fixed panel of the graph itself (vertices and arcs).
And a dynamic divider that is updated with each click move in the logical part.

The interface displays the graph as a drawing, the progress of the agents and insects.
At any given moment, the data of all the agents (thesis, score and speed), the number of the stage and the time left until the end of the stage are displayed.


**The panel** - The panel is a permanent drawing of the graph (because these data do not change during the game).
Its creation takes place in the logical stage of the initialization of the game in which the department receives the graph data from the server - the data reaches the logical part in order to allow the graph to be drawn.
According to the information of the locations and the data of the arches.


**The dynamic part** - This part is responsible for updating the agents' positions on the panel according to the data coming from the logical part of the game.
Same goes for the location of the insects and their update on the frame