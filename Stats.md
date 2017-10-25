## Jobs

A job is a compilation request. A command line like:
```
cl /c a.cpp b.cpp
```
creates 2 jobs:
* one for a.cpp 
* one for b.cpp

### Job hit
Number of cache hit for job requests.

### Job miss
Number of cache miss for job requests.

### Job unsupported
Number of jobs that were discarded because not supported.

Currently, this only happens when using PDB and PCH at the same time.
We support PDB and PCH individually but not both.
Caching is disabled but the compilation will still benefit automatic multithreading.

## Blobs

Blobs represent any compilation outputs: `.obj`, `.pch`, `.pdb` files.

A command line like:
```
cl /c /Yc a.cpp
```
would request 2 blobs:
* one for a.obj
* one for a.pch

### Blob Hit
Number of cache hit for blob requests

### Blob Miss
Number of cache miss for blob requests

## CPU Time

Time is measured per job.
The real compilation time might be shorter as jobs are run in parallel.

### CPU Time Compiling
Time spent compiling

### CPU Time Saved
Time saved by fetching from the cache
