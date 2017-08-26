## Sites and size

Let's first thing of the building blocks of a square lattice, well it's square,
as you can se here:

![square lattice](images/square-lattice.png)

However it can be seen as just a little dot inside the square, and that
repeated trough the space, if we assume the side of the square is 1, our lattice
representation in vegas would start:

```json
{
    "size": [1, 1, 1],
    "sites": [
        {"kind": "blue", "position": [0, 0, 0]}
    ],
    "vertices": []
}
```

## Vertices

Then what about the vertices, the vertices can also be sen as a motif as shown
below:

![square lattice vertices](images/square-lattice-vertices.png)

The vertices can also be seen as a motif as just stated, the unit cell
contains two vertices, one from the first site to the first site of the
unitcell inmediately to the right, this is represented in vegas lattice as:

```json
{"source": 0, "target": 0, "delta": [1, 0, 0]}
```

The second vertex goes from the firs site of the unitcell, to the site
inmediately above, this can be represented as:

```json
{"source": 0, "target": 0, "delta": [0, 1, 0]}
```

## Unitcell representation

Now with the site and two vertices, the unitcell can be represented as:

```json
{
    "size": [1, 1, 1],
    "sites": [
        {"kind": "blue", "position": [0, 0, 0]}
    ],
    "vertices": [
        {"source": 0, "target": 0, "delta": [1, 0, 0], "tags": ["green"]},
        {"source": 0, "target": 0, "delta": [0, 1, 0], "tags": ["red"]}
    ]
}
```

The tags are completely optional, but good to illustrate the point hereby.

## Expanding the cell

One of the core features of vegas lattice is the ability to grow this small
latices into bigger ones. If the `json` representation above is saved to a
[`squared.json`](examples/squared.json) file, one could issue the following
command:

```bash
$ vegas-lattice expand --x 3 --y 3 squared.json
{
  "size": [ 3.0, 3.0, 1.0 ],
  "sites": [
    { "kind": "blue", "position": [ 0.0, 0.0, 0.0 ], "tags": null },
    { "kind": "blue", "position": [ 1.0, 0.0, 0.0 ], "tags": null },
    { "kind": "blue", "position": [ 2.0, 0.0, 0.0 ], "tags": null },
    { "kind": "blue", "position": [ 0.0, 1.0, 0.0 ], "tags": null },
    { "kind": "blue", "position": [ 1.0, 1.0, 0.0 ], "tags": null },
    { "kind": "blue", "position": [ 2.0, 1.0, 0.0 ], "tags": null },
    { "kind": "blue", "position": [ 0.0, 2.0, 0.0 ], "tags": null },
    { "kind": "blue", "position": [ 1.0, 2.0, 0.0 ], "tags": null },
    { "kind": "blue", "position": [ 2.0, 2.0, 0.0 ], "tags": null }
  ],
  "vertices": [
    { "source": 0, "target": 1, "delta": [ 0, 0, 0 ], "tags": [ "green" ] },
    { "source": 0, "target": 3, "delta": [ 0, 0, 0 ], "tags": [ "red" ] },
    { "source": 1, "target": 2, "delta": [ 0, 0, 0 ], "tags": [ "green" ] },
    { "source": 1, "target": 4, "delta": [ 0, 0, 0 ], "tags": [ "red" ] },
    { "source": 2, "target": 0, "delta": [ 1, 0, 0 ], "tags": [ "green" ] },
    { "source": 2, "target": 5, "delta": [ 0, 0, 0 ], "tags": [ "red" ] },
    { "source": 3, "target": 4, "delta": [ 0, 0, 0 ], "tags": [ "green" ] },
    { "source": 3, "target": 6, "delta": [ 0, 0, 0 ], "tags": [ "red" ] },
    { "source": 4, "target": 5, "delta": [ 0, 0, 0 ], "tags": [ "green" ] },
    { "source": 4, "target": 7, "delta": [ 0, 0, 0 ], "tags": [ "red" ] },
    { "source": 5, "target": 3, "delta": [ 1, 0, 0 ], "tags": [ "green" ] },
    { "source": 5, "target": 8, "delta": [ 0, 0, 0 ], "tags": [ "red" ] },
    { "source": 6, "target": 7, "delta": [ 0, 0, 0 ], "tags": [ "green" ] },
    { "source": 6, "target": 0, "delta": [ 0, 1, 0 ], "tags": [ "red" ] },
    { "source": 7, "target": 8, "delta": [ 0, 0, 0 ], "tags": [ "green" ] },
    { "source": 7, "target": 1, "delta": [ 0, 1, 0 ], "tags": [ "red" ] },
    { "source": 8, "target": 6, "delta": [ 1, 0, 0 ], "tags": [ "green" ] },
    { "source": 8, "target": 2, "delta": [ 0, 1, 0 ], "tags": [ "red" ] }
  ]
}
```

Where I modified the output to better fit the screen.

## Extending the concept to 3D

As the eager reader can see, the concept is readily translatable two three
dimensions, or many more dymensions for that matter, a cubic lattice would
have just one more vertex in the vertices list.

![cubic unit cell](images/cubic.png)

This cubic cell can be represented by the lattice description:

```json
{
    "size": [1, 1, 1],
    "sites": [
        {"kind": "blue", "position": [0, 0, 0]}
    ],
    "vertices": [
        {"source": 0, "target": 0, "delta": [1, 0, 0], "tags": ["green"]},
        {"source": 0, "target": 0, "delta": [0, 1, 0], "tags": ["red"]}
        {"source": 0, "target": 0, "delta": [0, 0, 1], "tags": ["yellow"]}
    ]
}
```

This concept extend to any number of dimensions, however, for the sake of
simplicity vegas lattice is limited to only work on three.

## More complex lattice

A similar analysis can be made for the Kagome lattice, that is shown bellow,

![kagome unit cell](images/kagome.png)