If your shapes require SVG images you can either load them manualy as SVG symbols or you can use _sankey.loadSvgImage(imagesPath, ...svgSymbolFilenames)_ for dynamic loading.

```javascript
// ./preview/src/js/main.js
const svgSymbolFilenames =
    ['station-low',
     'station-medium',
     'station-high',
     'station-not-available',
     'buffer-low',
     'buffer-medium',
     'buffer-high',
     'buffer-not-available'];

function init(){
    // Rest of initialization

    (function loadExternalImages(){
        const imagesPath = './src/images/';
        sankey.loadSvgImage(imagesPath, ...svgSymbolFilenames);
    })();

    // Rest of initialization
}
window.onload = init;
```

***
[⬅️ 2.iii. Options (Settings)](../wiki/Options-(Settings)) ✥ [ 2.v. d3.js canvas ➡️](../wiki/d3.js-canvas)