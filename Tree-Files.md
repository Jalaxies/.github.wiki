# Tree Files
Jalaxies tree files aim to preprocess as much information as possible before any actual SAM code is run. A significant proportion of most SAM's runtime is spent constructing the halo merger tree and then populating it with galaxies, this step is fully deterministic and independent of the SAM prescription code.

As opposed to many SAMs, Jalaxies run's on a galaxy-first approach rather than a halo-first approach. This means that rather than each subhalo containing a list of relevant galaxies it owns, instead each galaxy contains owns the data about it's parent subhalo. While this methodology does lead to some duplication of data (as multiple galaxies can reside in the same subhalo, and thus retain duplicate information about it), it has some key advantages over the traditional approach. Mainly, one the number of unique galaxies within a tree is known, we can assign a block of memory to exactly that size. When running the core loop of the SAM, we simply need to repeatedly process this single block of memory, without needing to constantly pass galaxies from one halo substructure to another before updating.

## Methodology
Tree-file processing can be split into several distinct steps:
1. [Tree file pre-processing](#Tree-file-pre-processing)
2. [FoF group processing](#FoF-group-processing)
3. Galaxy Creation and propagation
4. Memory block creation
5. Memory block optimization


### Tree-file pre-processing
In order to optimize for the core SAM loop within Jalaxies, it is incredibly important to know before hand the exact size of the "minimum compute unit". In other words, the exact minimum number of galaxies that can be processed in parallel. As Jalaxies uses a galaxy-first approach, the minimum compute unit is simply whichever tree has the most unique galaxies within it. If there are 5 trees, which all require: 4, 5, 100, 3, and 2 galaxies respectively, the minimum compute unit would be 100. While in theory this could be further broken down to the FoF group level, in practice galaxies jump around FoF groups too sporadically for us to be able to reliably narrow down to the individual FoF level, as galaxies are always self contained within their parent tree, we know with certainty if we process an entire tree we always fully encapsulate all possible permutations of the galaxies within that tree. In practice, the size of most trees fill be far lower than the minimum compute unit, in this case multiple smaller trees can be run within the same parallel block.

Before processing any galaxies, Jalaxies must first pre-process the entire tree file, obtaining the minimum compute unit for the file. This value will inform the tree-processor exactly how large to set each block of memory. 

### FoF group processing

