# Entities
Entities will be used inside your model and later used for creating shapes. Entities are nodes inside your model. All entities must extend _EntityBase_ class. 

### EntityBase class
#### Definitions
| Title | Description |
| ---- | ----|
| constructor() | Base constructor will just provide uniq id to each instance. |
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
This is how you extend your class with _EntityBase_.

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
| constructor(id, width, height) | id should match entitys id that this shape represents. Width and height are total dimensions of the drawing that will be made. That's sometimes width and height of an SVG image that is used for that shape. |
| id()|  Useful for uniquely identifying entities and bridging between entities and shapes. |
| width() | Returns width of shape. |
| height() | Returns height of shape. |
| Render() | Method that has no implementations. Every shape class that extends _ShapeBase_ class should provide its own implementation. |
| SetLocation(x, y) | Sets location at _x_ and _y_. |
| GetBoundingBox() | Gets bounding box (i.e. rectangle) points (x1, y1, x2, y2) where (x1, y1) represents upper left corner and (x2, y2) lower right corner. |
| Translate(deltaX, deltaY) | Translates shape for _deltaX_ in x direction and _deltaY_ in y direction. |

#### Source code
```javascript
// ./sankey/src/js/visualisations/ShapeBase.js
export default class ShapeBase{
    constructor(id, width, height){
        this._id = id;
        this._width = width;
        this._height = height;
        this.x = 0;
        this.y = 0;
    }

    get id() { return this._id; }
    get width() { return this._width; }
    get height() { return this._height; }

    Render() { }

    SetLocation(x, y){
        this.x = x;
        this.y = y;
    }

    GetBoundingBox(){
        return {
            x1: this.x,
            y1: this.y,
            x2: this.x + this.width,
            y2: this.y + this.height,
        };
    }

    Translate(deltaX, deltaY){
        this.x = this.x + deltaX;
        this.y = this.y + deltaY;
    }
}
```

### Creating custom shapes
This is how you extend your class with _ShapeBase_.

```javascript
// ./preview/src/js/shapes/Station.js
const stationSvgIdCode = {
    [sankey.EfficiencyLevel.Low]:    '#station-low',
    [sankey.EfficiencyLevel.Medium]: '#station-medium',
    [sankey.EfficiencyLevel.High]:   '#station-high',
    [undefined]:                     '#station-not-available',
    [null]:                          '#station-not-available',
};

export default class Station extends sankey.ShapeBase {
    constructor(id, label, efficiencyLevel, efficiencyRelativeAmountLabel){
        super(id, 75, 68.05);
        this._label = label;
        this._efficiencyLevel = efficiencyLevel;
        this._efficiencyRelativeAmountLabel = efficiencyRelativeAmountLabel;
    }

    get label() { return this._label; }
    get efficiencyLevel() { return this._efficiencyLevel; }
    get efficiencyRelativeAmountLabel() { return this._efficiencyRelativeAmountLabel; }

    Render(){
        const group =
            d3
            .select('#canvas')
            .append("g");

        group
            .append('use')
            .attr('href', stationSvgIdCode[this.efficiencyLevel])
            .attr('width', this.width)
            .attr('height', this.height)
            .attr('x', this.x)
            .attr('y', this.y);

        const label =
            group
            .append('text')
            .attr('x', this.x + 5)
            .attr('y', this.y + 49)
            .text(this.label || 'N/A')
            .attr('font-family', 'sans-serif')
            .attr('font-size', '10px')
            .attr('fill', 'white');

        const efficiencyRelativeAmountLabel =
            group
            .append('text')
            .attr('x', this.x + 5)
            .attr('y', this.y + 62)
            .text(this.efficiencyRelativeAmountLabel || 'N/A')
            .attr('font-family', 'sans-serif')
            .attr('font-size', '11px')
            .attr('fill', 'white');
    }
}
```
In _preview_ project SVG images are preloaded and afterwards used by adding [<use> SVG tag]
(https://developer.mozilla.org/en-US/docs/Web/SVG/Element/use) and id of the SVG image. _#station-low_ is one example of SVG symbol id. SVG images are chosen depending on the EfficiencyLevel and that's why there is a map _stationSvgIdCode_ defined.  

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

***
<p align="center">
<a href="../wiki/Initial-setup">⬅️ Initial setup (How to run?) (2.i.)</a> 
💈 
<a href="../wiki/Options-(Settings)">Options (Settings) (2.iii.) ➡️ </a>
</p>