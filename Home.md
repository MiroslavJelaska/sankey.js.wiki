In this wiki you can find usage and implementation details.

For high overview take a look at [📃 README.md](https://github.com/MiroslavJelaska/sankey.js).

# How does using sankey.js look like?
High level overview of how to use and how does it work.

Points __from 1 to 3__ are important for those __interested in using__ this library and will be extensively covered in the chapter "2. How to use?". Points __from 4 to 12__ give a hint of __inner workings__. More details can be found in chapter "3. Hot it works?".

### How to use?
| # | Step details |
| - | ------------ |
| 1 | __Initial setup__ <ol><li>Load sankey.js and its dependancies. [More about dependacies](https://github.com/MiroslavJelaska/sankey.js/wiki#details-about-dependancies)</li><li>Define custom entities by extending _sankey.EntityBase_</li><li>Define custom shapes by extending _sankey.ShapeBase_ (Shapes are visual representation of entities)</li><li>Define _options_ (i.e. settings)</li><li>Load SVG images (only if they are needed for shapes)</li><li>Define d3.js _canvas_ that will be used for rendering</li></ol>|
| 2 | Create new _ModelManager()_ and use it to build your model. |
| 3 | Pass your model to _sankey.renderModel(model, canvas, options)_. |

### How it works?
| # | Step details |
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
| 12 | All shapes are rendered on _canvas_. This does not include links. They have were already rendered in previous step. |

# Details about dependancies
Has following dependancies:
   * [🔗 d3.js](https://d3js.org/) - Used for loading SVG images, rendering SVG nodes&links. 
   * [🔗 lodash](https://lodash.com/)  - Utility library used to at some occasions to write more elegant.
   * [🔗 js-enumeration](https://github.com/MiroslavJelaska/js-enumeration) - Small library which makes handling enumerations easier.


| 👉 Note|
| ------ |
|Currently dependancies are not automatically imported using __bower__ or __npm__. Include them from your local file system or CDN.|
