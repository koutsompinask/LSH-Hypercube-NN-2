# LSH / Hypercube / GNNS / MRNG nearest neighbour search on MNIST

Second assignment of a three-part university course on algorithmic problems.
It builds on the approximate nearest neighbour (ANN) search from part 1
(Locality Sensitive Hashing and Hypercube) and adds:

- an autoencoder (`Autoencoder.ipynb`, TensorFlow/Keras) that reduces the 784-pixel
  MNIST images to a small latent vector; the search structures are built on the
  latent vectors, while distances reported in the output are measured on the
  original images;
- graph-based search: GNNS (Graph Nearest Neighbour Search) and MRNG
  (Monotonic Relative Neighbourhood Graph) search;
- k-means style clustering (Lloyd, LSH range search, Hypercube range search) with
  silhouette evaluation.

Each program compares its approximate answer with a brute-force search over the
original images and prints the approximation factor and timings.

## Data

The data files are not tracked in git.

- `input.dat` and `query.dat`: the MNIST training (60000 images) and test
  (10000 images) idx files, `train-images-idx3-ubyte` and `t10k-images-idx3-ubyte`
  from http://yann.lecun.com/exdb/mnist/ (unzipped), renamed to `input.dat` and
  `query.dat`. The reader checks the idx magic number and the 28x28 image size.
- `x_train_enc<N>.txt` and `x_test_enc<N>.txt`: the encoded datasets, one image per
  line, space-separated integers. They are produced by `Autoencoder.ipynb`: the
  images are scaled to [0,1], the autoencoder is trained on MNIST, and the encoder
  output (sigmoid, multiplied by 255 and rounded to integers) is written with
  `np.savetxt` to `x_train_enc.txt` / `x_test_enc.txt`. The notebook as committed
  has a 10-unit latent layer; the 4 and 6 dimensional variants (`...enc4.txt`,
  `...enc6.txt`) require changing the last encoder layer and the decoder input
  size and renaming the output files. The programs default to the 4-dimensional files.

## Build

Requires a C++ compiler with OpenMP (g++).

```
make          # builds lsh, cube, cluster, graph_search
make clean
```

## Usage

Arguments are `-flag value` pairs. Every program also asks interactively how many
data points to use, and (except `cluster`) how many queries to run; if `-o` is not
given it asks for an output file name (`d` selects the default). Output is written
to that file.

Common flags: `-d` input file (`input.dat`), `-q` query file (`query.dat`),
`-de` encoded input (`x_train_enc4.txt`), `-qe` encoded queries (`x_test_enc4.txt`),
`-o` output file.

| Program | Flags (default) |
|---|---|
| `lsh` | `-L` hash tables (5), `-k` hash functions per table (4), `-N` neighbours (1) |
| `cube` | `-k` hypercube dimensions (14, must be 1-30), `-M` max points checked (10), `-PROBES` vertices probed (2), `-N` neighbours (1) |
| `graph_search` | `-m` 1 = GNNS, anything else = MRNG (1), `-k` neighbours per graph node, GNNS (50), `-E` expansions (30), `-R` random restarts (1), `-l` candidates for MRNG search (20), `-N` neighbours (1) |
| `cluster` | `-i` input file, `-m` CLASSIC, LSH or HYPERCUBE (CLASSIC), `-c` config file (`cluster.conf`), `-complete` list the image numbers of every cluster |

`cluster.conf` keys: `number_of_clusters`, `number_of_vector_hash_tables`,
`number_of_vector_hash_functions`, `max_number_M_hypercube`,
`number_of_hypercube_dimensions`, `number_of_probes`.

Example:

```
./graph_search -m 1 -E 30 -k 50 -R 1 -N 1 -o out.txt
```

## Algorithms

- **LSH**: L hash tables, each combining k random projections
  `floor((p.v + t)/w)` into one bucket id; a query collects the points in its bucket
  in every table and returns the closest.
- **Hypercube**: k random projections are each mapped to a bit by a lazily
  coin-flipped function; points live on the vertices of a k-dimensional cube. A
  query inspects its vertex and then vertices at increasing Hamming distance, up
  to `M` points or `PROBES` vertices.
- **GNNS**: builds a directed k-NN graph with LSH (neighbours come from LSH
  buckets, not exact k-NN) and searches it with greedy walks from random start
  nodes, looking at up to `E` neighbours per step.
- **MRNG**: builds a graph where, for each node, the LSH-found nearest neighbour
  is added first and every other point q is added as an edge unless it is the
  longest side of a triangle with an existing neighbour. The search starts from
  the point closest to the dataset mean (the navigation node) and expands the best
  candidates.
- **Clustering**: k-means++ initialisation, then Lloyd, or range search with
  doubling radius using LSH or the hypercube. Silhouette is computed at the end.

## Known limitations

- MRNG construction is O(n^2) per node set (each point is tested against all
  others) and the candidates are tested in index order rather than by increasing
  distance, so the result is an approximation of a true MRNG.
- Nearest neighbours in the graphs come from LSH buckets, so they are approximate.
- `Mrng::search` can return the same node more than once in the result queue.
- The approximation factor is `distance found / true distance`; it becomes
  infinite/NaN if the true distance is exactly zero.
- The hash functions cast possibly negative doubles to `unsigned` (technically
  undefined behaviour, relied on to wrap).
- Hash table/hypercube lookups copy buckets by value, and the brute-force baseline
  uses a priority queue over the whole dataset; both are slow by design of the
  assignment, not optimised.
- The `-N` neighbour list in the output is ranked by distance in the encoded
  space; `cluster` ignores `-qe` and `-full`, and `cube` ignores `-R` and `-id`.
- The code has no automated tests, and the latest changes to it have not been
  compiled or run.
