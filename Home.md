# What is vegas-lattice-rs?

Vegas lattice is a convenient tool, or well a set of convenient tool to work
with lattice graphs. These graphs are often used in materials science
research as they are a good representation of atoms and bonds.

A lattice is represented by it's sites (nodes of a lattice graph) that can
represent say atoms in a crystal structure and vertices that can represent
short range interactions (such as exchange) or bonds.

## Rough spec

A site has,

* position: the spatial position of the site
* kind: the kind of the site (this could be element and such)
* tags: this is an optional list of strings to use as reference if need be.

A vertex has,

* source: the index of the source site in an ordered list of sites.
* target: same as above, but you know, the target.
* delta: a se of numbers that identify the virtual cell where the target is.

## Example

A linear chain can be described as a single site, this site would have an
index of `0` (the only option for now), then the vertices would be one with
`source: 0` and `target: 0`, the delta value would ve `delta: 1, 0, 0`, even
though the theory here applies to any number of dimensions, to keep things
simple we made it three, the delta means the site `0` is connected to the
site `0` in the next cell in the first dimension. If the converse vertex is
required, a second vertex might be added with `source: 0` and `target: 0` and
`delta: -1, 0, 0`, then the sites would be double connected.

## Now some real examples

- [Basic square lattice](square-example)