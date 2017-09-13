# Entities
Entities will be used inside your model and later used for creating shapes. Entities are nodes inside your model. All entities must extend _EntityBase_ class. 

### EntityBase class
_EntityBase_ base constructor will just provide uniq id to each instance.
#### Definitions
| Title | Description |
| ---- | ----|
| id |  Not only useful for uniquely identifying entities but also helpful for bridging between entities and shapes because both will share common id if they are related. |
#### Source code
```javascript
// ./sankey/src/js/model/EntityBase.js
export default class EntityBase {
    constructor(){
        this.id = Symbol('Vertex');
    }
}
```

### Creating custom entities
This is how you extend your class with _EntityBase_

```javascript
// ./preview/src/js/entities/Station.js
export default class Station extends sankey.EntityBase {
    constructor(label, efficiencyLevel, efficiencyRelativeAmountLabel){
        super();
        this._label = label;
        this._efficiencyLevel = efficiencyLevel;
        this._efficiencyRelativeAmountLabel = efficiencyRelativeAmountLabel;
    }
    get label() { return this._label; }
    get efficiencyLevel() { return this._efficiencyLevel; }
    get efficiencyRelativeAmountLabel() { return this._efficiencyRelativeAmountLabel; }
}
```
Feel free to add any custom properties or methods. Here _Station_ defines three custom properties _label_, _efficiencyLevel_, and _efficiencyRelativeAmountLabel_.

# Shapes
All shapes extend _BaseShape_ class.

### ShapeBase class
By extending a class with _ShapeBase_ you can identify each entity instance with its visual representation i.e. shape. Besides uniq identification _ShapeBase_ provides useful properties and methods used for layouting.
#### Definitions
| Title | Description |
| ---- | ----|
| id()|  Useful for uniquely identifying entities and bridging between entities and shapes. |
| width() ||
| height() ||
|() ||
|() ||

#### Source code
```javascript
// ./sankey/src/js/model/EntityBase.js
export default class EntityBase {
    constructor(){
        this.id = Symbol('Vertex');
    }
}
```

# Bridging between entities and shapes
Available options will be discussed in another wiki page but it is appropriate to mention here how to bridge between entities and shapes. Inside _options_ add property _entityToShapeMap_ which will have functions that map Entity → Shape. Class name is used as a key value for this map (dictionary).
```javascript
// ./preview/src/js/main.js
const options = {
    // Other definitions
    entityToShapeMap: {
        'Buffer':  entity => new BufferShape(entity.id, entity.label, entity.efficiencyLevel),
        'Drain':   entity => new DrainShape(entity.id),
        'Source':  entity => new SourceShape(entity.id),
        'Station': entity => new StationShape(entity.id, entity.label, entity.efficiencyLevel, entity.efficiencyRelativeAmountLabel),
    },
    // Other definitions
};
```
