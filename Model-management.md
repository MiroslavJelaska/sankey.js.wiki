## class sankey.ModelManager
Provides a way to build graph model from custom entities while keeping data integrity in check.
#### Definitions
| Title | Description |
| ---- | ----|
| constructor() | Create new _ModelManager_. |
| AddVertex(entity, isSource)| Registers vertex in the model. It it is a source node set _isSource_ to _true_. |
| AddEdge(vertexTriplet)| Registers edge between two vertices. The argument is triplet _[fromVertex, toVertex, intensity]_ where _fromVertex_ and _toVertex_ are references to the instances of a class that extends _EntityBase_ class. _intensity_ argument is optional and it is set to 0 by default|
| AddEdges(vertexTriplets) | Registers whole array of _vertexTriplets_. Internaly calls _AddEdge(vertexTriplet)_ for each element.  |
| GetOutgoingEdge(vertexId) | Gets all outgoing edges for vertex that has id set to _vertexId_.  |
| GetOutgoingVertex(vertexId) | For vertex A that has id set to _vertexId_ method returns all vertices that A vertex "points to" i.e. has an outgoing flow to.  |
| GetIncomingEdge(vertexId) | Gets all incoming edges for vertex that has id set to _vertexId_. |
| GetIncomingVertex(vertexId) | For vertex A that has id set to _vertexId_ method returns all vertices that "point to" A vertex i.e. all vertices that have an outging flow to A. |
| AddVertecesAndEdges (vertecesAndOutgoingFlowsCollection)| . |
| IsValid() | Every time a new vertex or new edge is registered an integrity check is done as part of preconditions. But there are some things that can only be validated on the very end of model building. _IsValid()_ does validations which can only be done when you are confident that you don't want to register any additional vertex or edge. An example of such validation is to make sure model has exactly one source  (start) vertex. |
| Get(id) | Gets vertex by vertex _id_. |

## Model management
Model management process can be described with these steps:
1. Create new ModelManager
2. Create Entities
3. Register Entities 
4. Create Edges
5. Register Edges

#### 1. Create new ModelManager
One ModelManager represents one self contained model and provides methods for manipulation.
```javascript
// ./preview/src/js/generateDummyProductionLine.js
const modelManager = new sankey.ModelManager();
// Code from 2. Create Entities
```

#### 2. Create Entities
Create instances of the entities that you would like to incorporate in the model. If you need a guide on defining custom entities visit [2.ii. Custom entities and shapes](../wiki/Custom-entities-and-shapes).

```javascript
// Code from 1. Create new ModelManager
const source = new SourceEntity();
const drain = new DrainEntity();

const
    s1  = new StationEntity('1STAR-0A', sankey.EfficiencyLevel.High, '90%'),
    s2  = new StationEntity('2STAR-06', sankey.EfficiencyLevel.High, '90%'),
    s3  = new StationEntity('3FA01', sankey.EfficiencyLevel.High, '90%'),
    s4  = new StationEntity('4FB02', sankey.EfficiencyLevel.High, '90%'),
    s5  = new StationEntity('5FC03', sankey.EfficiencyLevel.Low, '0%'),
    s6  = new StationEntity('6FC04', sankey.EfficiencyLevel.High, '90%'),
    s7  = new StationEntity('7FD01', sankey.EfficiencyLevel.High, '90%'),
    s8  = new StationEntity('8KAR9605', sankey.EfficiencyLevel.Medium),
    s9  = new StationEntity('9MAN8695', sankey.EfficiencyLevel.High),
    s10 = new StationEntity('10FRS', sankey.EfficiencyLevel.Low, '20%'),
    s11 = new StationEntity('11QP-98', sankey.EfficiencyLevel.Medium, '70%'),
    s12 = new StationEntity('12QA', sankey.EfficiencyLevel.High),
    s13 = new StationEntity('13FIN', sankey.EfficiencyLevel.High, '90%');

const
    buffer1 = new BufferEntity('3/12', sankey.EfficiencyLevel.High),
    buffer2 = new BufferEntity('80%', sankey.EfficiencyLevel.Medium),
    buffer3 = new BufferEntity('50%', sankey.EfficiencyLevel.High);

// Code from 3. Register Entities 
```

####  3. Register Entities 
Use _AddVertex(entity, isSource)_ method to add new vertices. 
Don't forget to define your source node. Model should have exactly one source node. To add node as a source node  set _isSource_ argument to _true_. In other case you can omit this argument altogether.

```javascript
// Code from 2. Create Entities
modelManager.AddVertex(source, true);
[drain, s1, s2, s3, s4, s5, s6, s7, s8, s9, s10, s11, s12, s13, buffer1, buffer2, buffer3]
.forEach(vertex => modelManager.AddVertex(vertex));
// Code from 4. Create Edges
```

#### 4. Create Edges
Edges are defined as triplets _[fromVertex, toVertex, intensity]_ where _fromVertex_ and _toVertex_ are references to the instances of a class that extends _EntityBase_ class. _intensity_ argument is optional and it is set to 0 by default.


```javascript
const edges = [
    [source, s1, 1.0],
    [s1, s2, 1.0],
    [s2, buffer1, 1.0],

        [buffer1, s3, 0.5],
        [s3, s4, 0.48],
            [s4, s5, 0.20],
            [s4, s6, 0.40],

            [s5, s7, 0.0],
            [s6, s7, 0.4],

        [buffer1, s8, 0.5],
        [s8, s9, 0.45],
        [s9, buffer2, 0.40],
        [buffer2, s10, 0.38],
        [s10, s11, 0.20],

    [s7, buffer3, 0.35],
    [s11, buffer3, 0.20],
    [buffer3, s12, 0.30],
    [s12, s13, 0.30],
    [s13, drain, 0.30],
];
// Code from 4. Create Edges
```

#### 5. Register Edges
To register edges use _AddEdge(vertexTriplet)_ for single entry, or _AddEdges(vertexTriplets)_ for collection of them.
```javascript
// Code from 5. Register Edges
modelManager.AddEdges(edges);
// Model is defined and ready for use.
```

***
<p align="center">
<a href="../wiki/d3.js-canvas">⬅️ d3.js canvas (2.v.)</a> 
💈 
<a href="../wiki/Render"> Render (2.vii.) ➡️ </a>
</p>
