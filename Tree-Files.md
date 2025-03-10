# Tree Files
Jalaxies tree files aim to preprocess as much information as possible before any actual SAM code is run. A significant proportion of most SAM's runtime is spent constructing the halo merger tree and then populating it with galaxies, this step is fully deterministic and independent of the SAM prescription code.

## Methodology
Tree processing can be split into several distinct steps:
1. Pre-processing
2. Halo construction
3. Chunk creation
4. Post-processing

### Pre-processing
Before the full tree file is processed, we first wish to only construct the skeleton of the halo-merger tree. We only care about the progenitors, descendants, and 