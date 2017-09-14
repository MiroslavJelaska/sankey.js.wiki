# How it works?
This chapter will not go into every aspect of implementation. Only most imporant concepts will be covered, and those are:
* [Partitioning the model](../wiki/Partitioning-the-model)
* [Normalization](../wiki/Normalization)
* [Link templating and gradients](../wiki/Link-templating-and-gradients)

The core of sankey.js can be found at _renderModel(productionLineModel, canvas, options)_ function since it comprises of all steps required for visualising a model.

#### Source code
```javascript
// ./sankey/src/js/visualisation/renderModel.js
export default function renderModel(productionLineModel, canvas, options){
    productionLineModel.IsValid();
    const columnPartitions = fromProductionModelToColumnPartitionsForVisualization(productionLineModel);
    const transposedColumnPartitions = transposeMatrix(columnPartitions);
    let columnPartitionsWithShapes = mapEntityPartitionsToShapePartitions(transposedColumnPartitions, options);
    columnPartitionsWithShapes = getNormalizedPartitions(columnPartitionsWithShapes, productionLineModel);
    applyLayout(options, columnPartitionsWithShapes);
    renderLinks(productionLineModel, columnPartitionsWithShapes, canvas, options);

    if(!options.link.color)
        renderGradients(canvas, options);

    renderShapes(columnPartitionsWithShapes, canvas);
}
```

#### Step details
For overview that include steps from 1 to 3 take a look at [Home](../wiki)

| # | Description |
| - | ------------ |
| inside _renderModel_ | _What follows is execution order which you do *not need to know* in order to use this library._ |
| 4 | Model is validated. |
| 5 | Entities are partitioned from model graph into columns of render graph.  |
| 6 | Partitioned tables are transposed for convenience.  |
| 7 | Entities are replaced with shapes representations. |
| 8 | If there are some shapes that have other shapes from the same column pointing to them they are moved to the next column. This is called normalisation.  |
| 9 | Layouting is applied according to the options provided. |
| 10 | Monochromatic links are rendered with metadata. |
| 11 | If options ask for lines with gradients, initial monochromatic lines are replaced by gradient ones. Link metadata is used for rendering. |
| 12 | All shapes are rendered on _canvas_. This does not include links. They were already rendered in previous step. |