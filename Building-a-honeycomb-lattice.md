Let's think about a more complex example such as the honeycomb lattice.

## Thinking in terms of the unit cell

The unitcell of a honeycomb lattice is the usual exagonal one with two sites
on it, as shown bellow

![honeycomb lattice](images/honeycomb-unitcell.png)

Although I made it so both sites have the same colors lets call the lower one
`0` and the upper one `1`, the geometry of this system cannot be expressed in
vegas lattice nowadays, since vegas-lattice does not support custom unit vectors
just yet, the connections on the other side are straight forwartd,

```json
{
    "size": ...,
    "sites": ...,
    "vertices": [
        {"source": 0, "target": 1, "delta": [0, 0, 0], "tags": ["red"]}
        {"source": 1, "target": 0, "delta": [1, 0, 0], "tags": ["green"]}
        {"source": 1, "target": 0, "delta": [0, 1, 0], "tags": ["yellow"]}
    ]
}
```

To overcome the limitation of the unit cell having other than canonical unit
vectors one can think of a centered cell, the unit cell above is not the only
possible figure that would fill all the space, it's just the one with less
sites and vertices. One possible cell with cannonical unit cell vectors would
be the one enclosed in the dotted rectangle.

## Thinking of the centered cell

With the said centered cell the space can be filled with the same pattern, as
shown bellow:

![honeycomb centered lattice](images/honeycomb-centered.png)

This unitcell is considerably more complex, 4 sites instead of 2, and 6
vertices instead of 3, plus the size and positions of the atoms are
considerably harder to compute. On the other hand, it can be represented by
vegas lattice, and also fills the space in a rectangle rather than a
parallelogram, this can be desired to save some cuts and achieve periodic
boudary conditions in certain geometries.

## Size and sites

Well, the size and positions of the sites can be easily computed using the
side of the hexagon as the unit, this way, the size in `x` would be
`2 * cos(30)` and the size in `y` would be just plain old `3`, this way,

```json
{
    "size": [1.7321, 3, 1],
    "sites": ...,
    "vertices": ...
}
```

To locate the sites, we'll start for the lower in `y` and go up,

```json
{
    "size": [1.7321, 3, 1],
    "sites": [
        {"kind": "blue", "position": [0, 0, 0]},
        {"kind": "blue", "position": [0.866, 0.5, 0]},
        {"kind": "blue", "position": [0.866, 1.5, 0]},
        {"kind": "blue", "position": [0, 2, 0]}
    ],
    "vertices": ...
}
```

Notice that, the positions of the sites are not a fraction of the size, but
are _real_ coordinates contained within the size of the cell, coordinates
bigger than the size or negative are also allowed though discouraged, since
is harder to reason about them.

## Up to the vertices,

Now computing the vertices seems easier, it's important to remember that the
`source` and `target` parameters need to keep the same ordering as the sites,
I'll put optional tags to make it easier for the reader to relate to the
picture above.

```json
{
    "size": [1.7321, 3, 1],
    "sites": [
        {"kind": "blue", "position": [0, 0, 0]},
        {"kind": "blue", "position": [0.866, 0.5, 0]},
        {"kind": "blue", "position": [0.866, 1.5, 0]},
        {"kind": "blue", "position": [0, 2, 0]}
    ],
    "vertices": [
        {"source": 0, "target": 1, "delta": [0, 0, 0], "tags": ["purple"]},
        {"source": 1, "target": 2, "delta": [0, 0, 0], "tags": ["green"]},
        {"source": 2, "target": 3, "delta": [0, 0, 0], "tags": ["yellow"]},
        {"source": 3, "target": 0, "delta": [0, 1, 0], "tags": ["crimson"]},
        {"source": 1, "target": 0, "delta": [1, 0, 0], "tags": ["pink"]},
        {"source": 2, "target": 3, "delta": [1, 0, 0], "tags": ["red"]},
    ]
}
```

This one represents the honeycomb lattice on vegas lattice, feel free to
[download this example](examples/honeycomb.json).

## More complex lattice

A similar analysis can be made for the Kagome lattice, that is shown bellow,

![kagome unit cell](images/kagome.png)