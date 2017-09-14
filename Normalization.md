It is important to note that at normalisation stage we are handling shapes not entities. For a reminder you can take a look at the table below and see at which point it is applied.

| # | Step details |
| - | ------------ |
| inside _renderModel_ | _What follows is execution order which you do *not need to know* in order to use this library._ |
| 4 | Model is validated. |
| 5 | Entities are partitioned from model graph into columns of render graph.  |
| 6 | Partitioned tables are transposed for convenience.  |
| 7 | Entities are replaced with shapes representations. |
| 8 | If there are some shapes that have other shapes from the same column pointing to them they are moved to the next column. This is called normalisation.  |

Lets assume that are nodes B and C which are in the same column. C has a flow to B. This is a kind of situation which requires normalisation since flow line that would be drawn is a real trouble maker. Just take a look at the image below. 

![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/normalization-before.svg)

In this case we pick one of those two and then move it to a newly added column on the right. But there is one additional thing in that process. Since we want to preserve vertical positions of the nodes we insert imaginary nodes. Imaginary nodes only have bounding box/dimensions but do not contain any business data nor are rendering any content. Imaginary nodes are just space fillers. To make a point more clear, on the image below there are  rectangles with red border on places where these __invisible nodes__ would be.

![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/normalization-after.svg)

That looks better! 👌