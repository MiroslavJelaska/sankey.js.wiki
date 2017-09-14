All possible option fields can be found in the example option below. Each of those will be explained more details .

```javascript
const options = {
    layout: {
        alignToOtherElementsInTheSameColumn: ['left', 'center'][1],
        verticalDistributionToCanvas: ['top', 'center'][1],
    },
    window: {
        margin: {
            top: 50,
            left: 50,
        }
    },
    shape: {
        margin: {
            top: 80,
            right: 85,
        }
    },
    link: {
        //color: 'blue',
        maxWidth: 46,
        opacity: 0.65,
    },
    entityToShapeMap: {
        'Buffer':  entity => new BufferShape(entity.id, entity.label, entity.efficiencyLevel),
        'Drain':   entity => new DrainShape(entity.id),
        'Source':  entity => new SourceShape(entity.id),
        'Station': entity => new StationShape(entity.id, entity.label, entity.efficiencyLevel, entity.efficiencyRelativeAmountLabel),
    },
    colorCodeForLevel: {
        [sankey.EfficiencyLevel.Low]:    '#F60A20',
        [sankey.EfficiencyLevel.Medium]: '#FF7F00',
        [sankey.EfficiencyLevel.High]:   '#8fb239',
        [undefined]:                     'gray',
        [null]:                          'gray'
    }
};
```

### layout.alignToOtherElementsInTheSameColumn
Shapes that are in the same column can be aligned either to the left side or by center. Center finds the wides element in the column and centers the rest according to it.

| left | center |
| -- | -- | 
| ![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/column-alignment-left.svg) | ![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/column-alignment-center.svg)|

### layout.verticalDistributionToCanvas
Shapes can be vericaly distributed either by top or center.

_top_ alignment aigns all shapes from the same row to the top. margin.top is applied between rows, not shapes from the same column.

_center_ alignment finds the tallest column and takes line that goes through it for reference. That line is center line and all other columns adjust according to it.

| top | center |
| -- | -- | 
| ![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/vertical-distribution-top.svg) | ![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/vertical-distribution-center.svg)|

### window.margin & shape.margin
There are four available margins:
```javascript
{
   window: {
        margin: {
            top: {number},
            left: {number}
        }
    },
    shape: {
        margin: {
            top: {number},
            right: {number},
        }
    }
}
```
_window_ margins determine distance of rendered shapes from edges of the window. _shape_ margins define distances among adjacent shapes.

![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/margines.svg)

### link
Links can be either as monochromatic or two colour gradient. Colours can be used to indicate relative intensity of flow from one node to another. To set monochromatic colour just define _color_, like so...

```javascript
    link: {
        color: 'blue',
        maxWidth: 46,
        opacity: 0.65,
    }
```
When _color_ field is defined gradient will not be rendered. On the other hand to define colour of gradients on both sides by defining these mappings:

``` javascript
    colorCodeForLevel: {
        [sankey.EfficiencyLevel.Low]:    '#F60A20',
        [sankey.EfficiencyLevel.Medium]: '#FF7F00',
        [sankey.EfficiencyLevel.High]:   '#8fb239',
        [undefined]:                     'gray',
        [null]:                          'gray'
    }
```

| monochromatic | two coloured gradient |
| -- | -- | 
| <img src="https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/monochromatic.svg" width="50%"/> | <img src="https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/two-colored-gradients.svg" width="50%"/> |

| 👉 Note|
| ------ |
|Currently _EfficiencyLevel_ enumeration is baked-in _sankey.js_ but it should not pose a problem to make one of your own with more levels or multiple coloured gradient combinations. If that's something that you would like to do. |

By setting _maxWidth_ you define what will be total height of the link that represents 100% of the value. The widht of outgoing flows is then simple to calculate. It is ```edge.intensity * options.link.maxWidth```. 

<img src="https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/flow-height-split.svg" width="50%"/>

Opacity (aka transparency, Alpha) is defined by _opacity_ and accepts numerical values in the range [0.0, 1.0].

***
<p align="center">
<a href="../wiki/Custom-entities-and-shapes">⬅️ Custom entities and shapes (2.ii.)</a> 
💈 
<a href="../wiki/SVG-images-for-shapes">SVG images for shapes (2.iv.) ➡️ </a>
</p>