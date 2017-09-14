_renderGradients(svg, options)_ uses existing paths in SVG image for rendering gradients. Since it was a bit complicated to find a matching edge entities for each of those SVG links I took different approach. SVG paths that are rendered are serve as a template for gradient rendering by storing metadata in _data-_ attributes.

The following snippet show how those attributes are added along the path itself.
```javascript
// ./sankey/src/js/visualisation/renderLinks.js
flowGroup
.append('path')
.attr('d', lineFunction(lineData))
.attr('class', 'flow')
.attr('data-gradient-start', options.colorCodeForLevel[edgeData.from.efficiencyLevel])
.attr('data-gradient-end', options.colorCodeForLevel[edgeData.to.efficiencyLevel])
.attr('data-intensity', edgeData.intensity || 0)
.attr('data-width', edgeData.width || 0)
.attr('stroke', options.link.color || 'black')
.style('stroke-opacity', options.link.opacity)
.attr('stroke-width', edgeData.width)
.attr('fill', 'none');
```
And this is result in the SVG itself.
```svg
<path 
 d="{{ some path parameters}}" 
 class="flow" 
 data-gradient-start="#8fb239" 
 data-gradient-end="#8fb239" 
 data-intensity="1" 
 data-width="46" 
 stroke="blue" 
 stroke-width="46" 
 fill="none" 
 style="stroke-opacity: 0.65;"></path>
```

Then when _renderGradients(svg, options)_ is called it will take path metadata into account. Gradient start and end colour, intensity, and maximum height of flow are defined in metadata.
_renderGradients(svg, options)_ will eventually slice path into small rectangles and apply interpolated colour gradient to each one of them making an illusion of continuous line with gradient along it.