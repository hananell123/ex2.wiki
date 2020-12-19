These are variables that we will use to run and optimize the game algorithm - managing the threads' sleep times, route calculations and the plots of locations between agents.

**SrcList / SrcLocation**- These structures are used to know at any given moment which insect each agent is chasing and what its location is, these structures are separated because there are functions that require the information separately

**GoingToEat** - A Boolean array that updates at any given moment which agent is currently on the Src vertex of the insect This information is important to us in order to know how to schedule the move and sleep times of the game thread

**AvrgSpeed** - This variable updates at any moment what the average speed is, also in order to know how to schedule the thread's sleep times

**dt** - this variable will be updated after each move what is the next sleep time of the thread based on the information it receives from the sleep time calculation functions (* set Dt)