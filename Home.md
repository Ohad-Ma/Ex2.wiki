![logo](https://imgur.com/z6oJb66.png)
# Behind the scene
In general there are **5** folders within the project:
1. data - holds the JSON files and images
2. docs - Java doc and a guide of this game
3. libs - Jar files needed for this game
4. src - contains two sub folders: "api","gameclient" and an inner folder: "util" where graphic classes lays
5. test - test files for each class

Each folder holds a piece of this project. On the side bar you can find deeper information about each folder


**`@Authors of the game are Saeed Esawi and Ohad Maday.`** 

## Our Idea of the algorithm - A simple and effective solution:


our solution to the pokemon game is to get high score which can be possible by catching each pokemon, each pokemon give us score. most importantly is by doing it
with the least amount of moves.
let's head toward the solution and simplify it too!
First of all: we make an initiation function which initiate for us the game and also shows it on the screen by using a GUI class (MyFrame) which can be found in this github.
This function above shows us if the game still running. If it does - we go through another function which can decide the next edge and
move to the most nearby pokemon which can be achieved by a function that holds the main solution. Let's call this function nextNode.
by given the game and a key to a specific vertex this function knows how to return a neighbor vertex that he is part of the shortest path
to the closest agent which we call the nextNode function on.
In other words:
In general that function returns a neighbor vertex which returned from using the Dijkstra's shortest path algorithm. Inside there was
Also a graph algo which contains the shortest path between nodes
and we in order to work on the graph we used the initiation function that initiate a directed weighted graph to an algorithm graph  

In general:
In our game we have a solution that will find first the nearby pokemon and then it will find the nearby shortest path
of the agent that we works on and then the pokemon. And then! We decide to move in that shortestpath
and then we use the paths we got from the functions that mentioned above.
Therefore we will have an effective game that will eat many pokemons.

### The hierarchy of the functions:

![Hierarchy](https://imgur.com/0h4Mjkj.png)
 


