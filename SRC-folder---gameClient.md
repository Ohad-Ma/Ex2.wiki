# gameClient:
This folder hold another folder "utils" which contains 4 graphics files :
* point3D - point on a graph.
* Range - a simple 1D range of shape [min,max].
* Range2D - This class represents a 2D Range, composed from two 1D Ranges.
* Range2Range - This class represents a simple world 2 frame conversion (both ways).

Example of making a Point3D object and its attributes that can be set and changed:

![point](https://imgur.com/bd7cx6s.png)

These four files above help with graphics.

## Rest of the files:

![otherfiles](https://imgur.com/c7LWa9z.png)

Each class of the classes above helps us making the game:

### Arena -
This class represents a multi Agents Arena which move on a graph - catch the Pokemons.
it receives a point3D as positions and contains various methods such as getAgents or getPokemons which we will get a list of CL_Agent and CL_Pokemon
if I want to call the object I'll simply write

`Arena arena = new Arena()`

and if I see what it suggests I'll get:

![arena](https://imgur.com/CtGlike.png)


### CL_Agent and CL_Pokemon:

Both classes give us objects on the game. Agents will be the players while pokemons.. we will have to catch em'! 
classes store information like speed of the agent, value of the pokemon, what its type (1 or -1 which says where the pokemon is located at: from lower edge to higher or opposite) their <x,y,z> positions too (geo_location)! 
If we want to make both objects we simply write:

`CL_Pokemon pokemon = new CL_Pokemon` and the same for CL_Agent.

Let's check how can they make us manipulate them!

![agent](https://imgur.com/k3Lj8d6.png)

*a note: CL_agent suppose to get a graph and a starting initiated node to be at! else we will face the merciless null pointer

and now for the CL_Pokemon:

![pokemon](https://imgur.com/B4sJqF5.png)

*another note: CL_Pokemon suppose to get a Point3D a type, a value, a speed and an edge_data which will show where it's at


### DWGraph_Algo:

This class represents a Graph-Theory Algorithms on a directed weighted graph that was implemented in gameClient.DWGraph_DS,
and also implements the given dw_graph_algorithms api.
 This class and the algorithm is based on a MinHeap data-structure and contain it as an inner class for easier understanding.

 This class contains all the requested methods:
            
 - init -> Init the graph on which this set of algorithms operates on.

- getGraph -> Return the underlying graph of which this class works

- copy -> Compute a deep copy of this weighted graph.

- isConnected -> Returns true if and only if (iff) there is a valid path from each node to each
     * other node. NOTE: assume directional graph (all n*(n-1) ordered pairs).
     * @return boolean
     * Explanation:
     * First we check whether the graph is empty or if there's one vertex. If happen -> returns true.
     * Then we get all the distances with dijkstra algorithm and we walk with a node all over the vertices.
     * If one of the distances that found in dijkstra is MAX_VALUE (or infinity) the it will return false
     * because it's obvious that the graph isn't connected if one of the nodes isn't reachable.
     * If the above doesn't happen the graph is connected

- shortestPathDist ->      * returns the length of the shortest path between src to dest
     * Note: if no such path --> returns -1
     * @param src - start node
     * @param dest - end (target) node
     * @return double
     * Explanation:
     * We use Map.Entry which is like Pairs to store all the shortest paths using dijkstra algorithm
     * Then if there is no such path we return -1  or return the distance we got.

- shortestPath -> eturns the the shortest path between src to dest - as an ordered List of nodes:
     * src--> n1-->n2-->...dest
     * see: https://en.wikipedia.org/wiki/Shortest_path_problem
     * Note if no such path --> returns null;

- other two private functions and an inner class ( each has an explanation)
`For deeper look just open the JAVADOC which located in the docs folder`


For example if I would want to make a new graph_algo object I'll simply write:

`dw_graph_algorithms graph = new DWGraph_Algo()`

Now let's check for manipulations I can do on graph object:

![graph algo](https://imgur.com/cd7QVrt.png)

An example for the usage of init method which would take a directed weighted graph and let us manipulate it with algorithms :

1. `dw_graph_algorithms graph = new DWGraph_Algo();`

2. `directed_weighted_graph g = new DWGraph_DS();`

3. `graph.init(g);`



### DWGraph_DS:

This class represents a directional weighted graph which is implemented by given directed_weighted_graph api.
In addition, this class contains functions that aid us building a directed weighted graph
 * such as:
   - connect : connect a vertex with another (one sided cause of directed graph)
   - addNode : add a vertex to a graph
   - getV : returns a collection of all vertices
   - getE : returns a list of each node's connected vertices
   - removeNode : removes a node
   - removeEdge : detach an Edge from a graph
   and other setters/getters.

Finally, This class is also built on 4 maps mostly due to ease of access of data and efficiency (time complexity of O(1)) which suits the requested time complexities, hashsets and Entry that works like Pair.

**It IS the data structure the directed weighted graph based on**

An example of DWGraph_DS object making:

`directed_weighted_graph graph = new DWGraph_DS()`

now let's check what this object has to offer:

![algo](https://imgur.com/A7wBLZ9.png)

let's try to add a new NodeData:

`graph.add(new NodeData(key))` where key is the vertex id

 
### EdgeData

This class represents an Edge object on a directed weighted graph which implemented by given edge_data api.

This class contains functions that help us define an Edge on a weighted directed graph such as: 
* setWeight,setTag and many getters/setters.

If I want to make a new EdgeData object I will simply write:

`edge_data edge = new EdgeData(src,dest,weight,info,tag)`

**Where src is the source vertex, dest is the destination vertex, weight is the weight of the edge, info is an info of the edge and tag**

### NodeData
This class represent a Vertex object on a graph which
 * implemented by given node_data api.
 * Contains functions that define a vertex on a directed weighted graph such as: setLocation and setWeight (which isn't used)

If I want to make a NodeData I'll simply write:

`node_data node = new NodeData()`

you have an option if you want to give the node a key, inside the `new NodeData(key)` or set the NodeData a key.

Let's check what this object has to offer:

![data](https://imgur.com/MGJBzXN.png)



### Ex2

This class is the most heavy part of the game (the core) and represents how the game will behave and,where will be the next location we will go to using methods:

* run()
* moveAgants(game_service game, directed_weighted_graph gg)
* init(game_service game)
* nextNode(directed_weighted_graph g, int src, game_service game)
* Further explanation is in the java doc and in the front wiki page

### GeoLocation
A class that represents a location/position `<x,y,z>` on a graph implemented by the given geo_location api.
 * Contains a distance function.

If we want to make a GeoLocation object we will write:

`geo_location location = new GeoLocation(x,y,z)` **where x,y,z are the coordination on the graph**

### MyFrame
This class represents a very simple GUI class to present a game on a graph. 
Contains an inner class which is in charge of the login panel (where you put info to enter the game)




















