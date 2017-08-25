A lattice is represented by it's sites (nodes of a lattice graph) that can
represent say atoms in a crystal structure and vertices that can represent
short range interactions (such as exchange) or bonds.

A site has,

* position: the spatial position of the site
* kind: the kind of the site (this could be element and such)
* tags: this is an optional list of strings to use as reference if need be.

A vertex has,

* source: the index of the source site in an ordered list of sites.
* target: same as above, but you know, the target.
* delta: a se of numbers that identify the virtual cell where the target is.
* tags: this is an optional list of strings to use as reference if need be.