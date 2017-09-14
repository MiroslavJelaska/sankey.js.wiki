Partitioning model into columns for further manipulation and finally rendering can be best described as using modified Breadth-First Search (BFS). Due to constraints model is Directed Acyclic Graph (DAG). DAG has some nice properties and we can use BFS for partitioning entities into columns. Algorithm starts with partitioning from a source node. Source entity is denoted on the images as a circle with grey ring. From that point on algorithm in each step expands to outgoing nodes and mark which entities have already been visited. Algorithm stops when all entities (nodes) are visited.

| # | Model | Column partitions |
| - | ----- | ----------------- |
| 1 | ![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/bfs-01-model.svg) | ![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/bfs-01-partitions.svg) |
| 2 | ![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/bfs-02-model.svg) | ![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/bfs-02-partitions.svg) |
| 3 | ![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/bfs-03-model.svg) | ![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/bfs-03-partitions.svg) |
| 4 | ![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/bfs-04-model.svg) | ![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/bfs-04-partitions.svg) |
| 5 | ![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/bfs-05-model.svg) | ![](https://github.com/MiroslavJelaska/sankey.js/blob/master/readme-resources/bfs-05-partitions.svg) |

In final step, 5th step, we get final result of partitioning. But we are not done yet. Nodes G and H from 4th column require normalisation. What does normalisation mean in our case and how to apply it find out in [Normalization](../wiki/Normalization).