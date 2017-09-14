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
<p align="center">
<a href="../wiki/Options-(Settings)">⬅️ Options (Settings) (2.iii.)</a> 
💈 
<a href="../wiki/d3.js-canvas">d3.js canvas (2.v.) ➡️ </a>
</p>