After learning the lattice file format we can start juping in to the available
lattice operations, a summary of them can be retrieved from the vegas lattice
cli:

```bash
$ vegas-lattice --help
Vegas lattice.

Usage:
    vegas-lattice check [<input>]
    vegas-lattice pretty [<input>]
    vegas-lattice drop [-x -y -z] [<input>]
    vegas-lattice expand [--along-x=<x> --along-y=<y> --along-z=<z>] [<input>]
    vegas-lattice alloy <source> (<target> <ratio>)... [<input>]
    vegas-lattice mask [--ppu=<ppu>] <mask> [<input>]
    vegas-lattice into (xyz|tsv) [<input>]
    vegas-lattice (-h | --help)
    vegas-lattice --version

Options:
    -p --ppu=<ppu>  Pixels per unit [default: 10].
    -h --help       Show this message.
    --version       Show version and exit.
```

## Most basic operations

The most basic operations are `check` and `pretty`.

The first one checks that a lattice input adheres to the lattice spec, it
would only complain about two things:

1. The size in the lattice file has negative values (altough this constrain
   can be droped in the future)
2. There are vertices referencing inexisting sites.

An example of invalid vertices can be seen bellow:

```json
{
    "size": [1, 1, 1],
    "sites": [
        {"kind": "A", "position": [0, 0, 0]}
    ],
    "vertices": [
        {"source": 0, "target": 0, "delta": [1, 0, 0], "tags": ["good"]},
        {"source": 0, "target": 1, "delta": [0, 1, 0], "tags": ["bad"]}
    ]
}
```

the bad vertex is referencing the site `1` but only the the index `0` can be
addressed in the sites array.

The second operation, `pretty` just prints the lattice in a human friendly representation,
by default, `vegas-lattice` will try to optimize for space by removing all withespace in
the lattice representation.

## Expand operation

The most crucial operation to vegas lattice is expand, this is the one that
takes a lattice (usually a unitcell) and expands it to a bigger lattice, for
example, if you take a [cubic lattice](examples/cubic.json) and apply the
following operation:

```bash
$ vegas-lattice expand cubic.json --along-x 2 --along-y 2 --along-z 2
...
```

You will end up with an 8 site lattice, the following image represents the
operation:

![cubic expansion](images/cubic.png)

## What's drop all about?

Well, as you saw in the expand operation, we keep the vertices that have a
delta those belong to neighboring cells and can be interpreted as periodic
boundary conditions, they also allow for future expansions of the lattice, if
you want to _drop_ this behavour you can use the `drop` operation. Let's remove
the periodic boundary conditions of the cubic lattice example we did before:

```bash
$ vegas-lattice expand cubic.json --along-x 2 --along-y 2 --along-z 2 | vegas-lattice drop -xy
...
```

You will end up with the same 8 site lattice, but notice how the periodic
boundary conditions are kept in `z`:

![cubic expansion and drop](images/cubic-drop-xy.png)

## Mask command

I wont go much into the details of the mask command, because is meant for nano
structure building rather than operation over lattices per se, this command
allows you to delete sites according to a pattern encoded on a png image, if
you use this [pattern](images/stripes.png),

![pattern](images/stripes.png)

And then apply it to a big lattice, using the following command:

```bash
$ vegas-lattice expand honeycomb.json --along-x 300 --along-y 200 \
| vegas-lattice mask stripes.png
...
```

you will end up with something like this:

![pattern](images/points.png)

All the vertices are kept consistent, the sites are kept with a probability
equal to the alpha of the image over the site.

## Filetype operations

The idea of vegas lattice is to be inter operable with many other software
products, thats why many `into` commands will be written, these transform a
vegas lattice representation into other formats for further processing, they
will be complemented by `from` commands that provided enough information will
build a vegas lattice representation. A little example of the `into xyz`
operation.

```bash
$ vl expand --along-x 2 examples/honeycomb.json | vl into xyz
0 0 0 blue
0.866 0.5 0 blue
0.866 1.5 0 blue
0 2 0 blue
1.7321 0 0 blue
2.5981 0.5 0 blue
2.5981 1.5 0 blue
1.7321 2 0 blue
```