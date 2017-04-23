# Traffic Simulation Game: Backend Development

_By Peter Chen_

April 22, 2017

## Introduction
The purpose and goals in this project have been outlined by Theodore Tenev, in the other page of our GitHub Wiki. Very briefly, we aim to develop a web application that simulates Network Traffic, specifically targeting the real-world problem of creating road networks. According to Braess's paradox, it is possible to create new or more roads that actually aggravate instead of alleviate traffic. Our simulation will allow users to interact with different models of road-networks, as well as create their own networks in order to satisfy customized scenarios. We have split our project roughly into three components: motivation and application, frontend development, and backend development. I will be focusing on the backend.

## Backend Development: Considerations
In our application, we aim to allow users to interact with preset models. These will be presented in the form of levels in a game, where users try to get from one node to another by choosing the best ways to build a route via other nodes. Each edge between two nodes will contain a weight, which is equal to the cost of travelling on that edge. In order to achieve the above, I have two options:
1. To hard-code different levels into the application
2. To create an algorithm that will generate suitable scenarios

The first option will be easier in terms of the predictability of our results, and is easy to control and monitor. However, the code in this option will not be easily malleable, posing future challenges for anyone who wishes to extend the levels of this game, as they will have to manually create new levels.

The second option, on the other hand, requires more preparation before the actual development. I would have to control for different parameters that would affect the outcome of the network traffic scenario. These parameters may include the number of cars, the number of nodes, the number of edges, which nodes are connected, and the relative weights of those edges. If an appropriate algorithm can be designed, however, this will allow for an infinitely more powerful game as the levels can go on and on. Therefore, I am currently researching the possibilities of devising such an algorithm to be implemented in our application.


## Backend Development: Integration with Frontend Library
Some further considerations to be taken into account are the frontend tools that are employed. We have discovered a JavaScript library called cytoscape.js that is designed for network graphs. Cytoscape provides a plethora of functions in their API so that it will be easier to implemented network graphs on a web application. While this definitely makes our lives easier as developers, it also introduced certain constraints, especially to the backend. More specifically, while the logic may not change, the implementation will be modified along with our choice of frontend library.

## Backend Development: Game Logic
Having stepped through some of the thought processes that had to happen before the game could even be designed, I then thought through exactly how the logic of our game should work. Ideally, we would be able to create scenarios of increasing difficulty. As exemplified in [Vax](http://vax.herokuapp.com/), our game would contain a short tutorial / walkthrough, explaining the core concepts of the game - including network traffic theory, etc. - and then allow them to start the game. This would familiarize the user to the way our game works, as well as the understanding required to do well in this game.

## Conclusion
This is, as of now, the main considerations we have taken going into this final project. We hope that our application will be of some real-world use. To this end, we would ideally commit several releases in the duration of this project, so that it can be tested and modified throughout this time.