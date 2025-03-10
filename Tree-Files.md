# Tree Files
Jalaxies tree files aim to preprocess as much information as possible before any actual SAM code is run. A significant proportion of most SAM's runtime is spent constructing the halo merger tree and then populating it with galaxies, this step is fully deterministic and independent of the SAM prescription code.

## Methodology
Tree-file processing can be split into several distinct steps:
1. Tree-file pre-processing
2. Tree-processing
3. Halo construction
4. Galaxy Creation

### Tree-file pre-processing
As Jalaxies is fundamentally parallel in design, it requires some level of knowledge about how many galaxies can be run in parallel at once. As each tree within a tree-file is a completely separate structure, and thus can be run completely in parallel, it makes sense that this is the minimum set of galaxies that can be run in parallel. However, some trees can get incredibly large, containing several thousand galaxies. This quantity is enough to potentially overload the VRAM of low-power GPUs, preventing Jalaxies from functioning at all.

With sufficient pre-processing, many FoF groups within a tree can also be run in parallel, changing the minimum set of galaxies that can be run in parallel to the size of the largest FoF group within a tree file. 

Jalaxies first runs through the tree file briefly and finds the largest FoF group size within the file, using this to inform the actual SAM of the minimum parallel chunk size it can use. 


### Tree pre-processing
Before each individual tree is processed, we first wish to only construct the skeleton of the halo-merger tree. We only care about the progenitors, descendants, and FoF-groups that each halo inhabits. By constructing only the bare minimum tree structure at this step, we save significantly on IO and memory while optimizing the FoF group read order.  

By constructing this simple merger tree, we are able to ascertain the order in which FoF groups need to run, as well as which FoF groups can be run in parallel.

### Halo construction
Halo construction is simply mapping all the basic properties from the tree-file to a JalaxiesHalo, any extra optional fields the user wishes to be added can be done here as well.

