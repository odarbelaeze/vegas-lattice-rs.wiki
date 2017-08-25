# Building a square lattice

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
        {"kind": "Blue", "position": [0, 0, 0]}
    ],
    "vertices": []
}
```

## Vertices

Then what about the vertices, the vertices can also be sen as a motif as shown
below:

![square lattice vertices](images/square-lattice-vertices.png)

The vertices can also be seen as a motif as just stated, the unit cell
contains to vertices one from the first site to the first site of the
unitcell inmediately to the right, this is represented in vegas lattice as

```json
{"source": 0, "target": 0, "delta": [1, 0, 0]}
```