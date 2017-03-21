Plum reads in three input files:
1. A parameter setting file.
2. A starting coordinate file.
3. A starting topology file.


The format of the Plum parameter setting files
---

The format of the Plum coordinate files.
---
A generic Plum coordinate file takes the following format:
```
6

0 t1 x1 y1 z1 c1
0 t2 x2 y2 z2 c2
0 t3 x3 y3 z3 c3
1 t4 x4 y4 z4 c4
2 t5 x5 y5 z5 c5
3 t6 x6 y6 z6 c6
```
The first line is the total number of atoms/beads in the starting configuration. The second line is intentionally left blank. The bead information starts from the third using the following format:
```
molecule-ID bead-type x y z charge
```

The format of the Plum topology files.
---