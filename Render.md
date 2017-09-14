If you have successfully completed all of previous steps then rendering the model is easy. Just call _renderModel(productionLineModel, canvas, options)_ method.

```javascript
// ./preview/src/js/main.js
function init(){
    // Other code

    sankey.renderModel(model, canvas, options);
}
window.onload = init;
```

***
[⬅️ 2.vi. Model management](../wiki/Model-management)