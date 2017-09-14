### class sankey.ModelManager
Provides a way to build graph model from custom entities while keeping data integrity in check.
#### Definitions
| Title | Description |
| ---- | ----|
| constructor() | Create new _ModelManager_. |
| AddVertex(entity, isSource) | Registers vertex in the model. |
| AddEdge(vertexTriplet) | Registers edge between two vertices. The argument is triplet _[fromVertex, toVertex, intensity]_ where _fromVertex_ and _toVertex_ are references to the instances of a class that extends _EntityBase_ class. _intensity_ argument is optional and it is set to 0 by default |
| AddEdges(newVertexTuples) | Registers whole array of _vertexTriplets_. Internaly calls _AddEdge(vertexTriplet)_ for each element.  |
| GetOutgoingEdge(vertexId) | Gets all outgoing edges for vertex that has id set to _vertexId_.  |
| GetOutgoingVertex(vertexId) | For vertex A that has id set to _vertexId_ method returns all vertices that A vertex "points to" i.e. has an outgoing flow to.  |
| GetIncomingEdge(vertexId) | Gets all incoming edges for vertex that has id set to _vertexId_. |
| GetIncomingVertex(vertexId) | For vertex A that has id set to _vertexId_ method returns all vertices that "point to" A vertex i.e. all vertices that have an outging flow to A. |

| AddVertecesAndEdges(vertecesAndOutgoingFlowsCollection) | . |
| IsValid() | . |
| Get(id) | Gets vertex by vertex _id_. |

***
[⬅️ 2.v. d3.js canvas](../wiki/d3.js-canvas) ✥ [ 2.vii. Render ➡️](../wiki/Render)