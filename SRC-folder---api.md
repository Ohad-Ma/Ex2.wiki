# api
These folder holds various interfaces that all has been implemented in the gameClient folder and in the implemented file there will be an example of how to use each: 

![panel](https://imgur.com/9miD3i1.png)

##  directed_weighted_graph:
An interface that represents a directional weighted graph. mostly in charge of the methods can be done on an directed weighted graph,
such as: addNode, getNode, getEdge ,connect,getV,getE,removeNode,removeEdge,nodeSize,edgeSize,getMC

**addNode** - adds a new node to the graph with the given node_data. runs on O(1)

**getNode** - returns the node_data by the node_id

**getEdge** - returns the data of the edge (src,dest), null if none.. runs on O(1)

**connect** - Connects an edge with weight w between node src to node dest. runs on O(1)

**getV()** - returns a pointer (shallow copy) for the collection representing all the nodes in the graph. runs on O(1)

**getE** - This method returns a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting (source) at the given node). runs on O(k) where k is the collection size

**removeNode** - Deletes the node (with the given ID) from the graph - and removes all edges which starts or ends at this node. This method runs in O(k), V.degree=k

**removeEdge** - Deletes the edge from the graph. runs in O(1)

**nodeSize** - returns the size of the vertices

**edgeSize** - returns the size of the edges

## dw_graph_algorithms
 An interface that represents a Directed (positive) Weighted Graph Theory Algorithms including:

1. clone(); (copy)
2. init(graph);
3. isConnected(); // strongly (all ordered pais connected)
  4. double shortestPathDist(int src, int dest);
  5. List<node_data> shortestPath(int src, int dest);
  6. Save(file); // JSON file
  7. Load(file); // JSON file

**clone(); (copy)** - Compute a deep copy of the directed weighted graph.

**init(graph)** - Init the graph on which this set of algorithms operates on.

**getGraph** - Return the underlying graph of which this class works.

**isConntected()** - Returns true if and only if (iff) there is a valid path from each node to each other node. AKA if the graph is **Strongly Connected**.

**shortestPathDist** - Returns the length of the shortest path between src to dest.

**shortestPath** - Returns the the shortest path between src to dest using Dijkstra's shortest path algorithm.

**save*** - Saves this weighted (directed) graph to the given file name - in JSON format.

**load** - This method load a graph to this graph algorithm.


## edge_data:
An interface that represents the set of operations applicable on a directional edge(src,dest) in a (directional) weighted graph.
such as: getSrc,getDest,getWeight,getInfo,setInfo,getTag,setTag.
 
**getSrc** - The id of the source node of this edge.

**getDest** - The id of the destination node of this edge. 

**getWeight** - return the weight of this edge (positive value). 

**getInfo** - Returns the remark (meta data) associated with this edge.

**setInfo** - Allows changing the remark (meta data) associated with this edge.

**getTag** - Temporal data (aka color: e,g, white, gray, black) which can be used be algorithms
	 
**setTag** - This method allows setting the "tag" value for temporal marking an edge - common
	  practice for marking by algorithms.

## game_service
An interface which represents the main functionality of the game-server, allowing a User the following:
 * 1. construct_a_Game(int type);
 * 2. getInfo(); getGraph(), getAgents(), getPokemon(); // JSON format:
 * 3. locateAgents();
 * 4. start_game()
 * 5. move(); // move all Agents
 * 6. chooseNextEdge(int agentID, int destNodeID); //main algorithm
 * 7. stop_game()
 * 8. login(long id): (for reporting the results of Ex2)


**getGraph** - Returns a JSON representation of graph as a JSON String.
	
**getPokemons** - Returns a JSON string, representing all Pokemons (fixed bonus coin).

**getAgents** - Returns a JSON string, representing all the Agents.

**addAgent** -  This method allows the user to add & locate the agents, all should be located in order to start a game.
   
**startGame** - Start a new game, return the time (new Date().getTime()) if a new game was started, else -1.

**isRunning** -  Returns the current status of the game (true: is running, false: NOT running).
	
**stopGame** - Stops the game, after this method the isRunning() will return false.

**chooseNextEdge** - This method is the main logical functionality, allows the client algorithm to direct each agent to the "next" edge. And return the time the action was performed (-1 if not performed).

**timeToEnd** - return the number of mili-seconds till the game is over

**chooseNextEdge** - This method is the main logical functionality, allows the client algorithm to direct each agent to the "next" edge.

**move** - moves all the agents along each edge, if the agent is on the node (nothing is done - requires to (int id, int next_node). Return a JSON like String - representing status of all the agents.
	
**login** - Performs a login - so the results of the game will be stored in the data-base after the game, requires Internet connection. Return: true iff the user was successfully logged-in to the server.data is stored: id, level, number of moves, grade & time.

## geo_location
An interface that represents a geo location <x,y,z>, aka Point3D. Contains <x,y,z> (A point) 

## node_data
An interface represents the set of operations applicable on a graph: node (vertex) in a (directional) weighted graph.

**getKey** - Returns the key (id) associated with this node.

**getLocation** - Returns the location of this node, if none return null.

**setLocation** - Allows changing this node's location.

**getWeight** - Returns the weight associated with this node.

**setWeight** - Allows changing this node's weight.

**getInfo** - Returns the remark (meta data) associated with this node.

**setInfo** - Allows changing the remark (meta data) associated with this node.

**getTag** - Temporal data (aka color: e,g, white, gray, black) which can be used be algorithms 

**setTag** - Allows setting the "tag" value for temporal marking an node - common practice for marking by algorithms.

	