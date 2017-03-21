Plum reads in three input files:
1. A parameter setting file.
2. A starting coordinate file.
3. A starting topology file.


The format of the Plum parameter setting files
---

The format of the Plum coordinate files.
---
A generic Plum coordinate file takes the following format.

Example 1:
```
6

0 P 0.0 0.0 0.0 -1
0 P 0.0 2.0 0.0 -1
0 P 2.0 0.0 0.0 -1
1 P 1.5 1.0 1.2  1
2 P 3.1 0.2 0.9  1
3 P 0.5 2.6 2.5  1
```
The first line is the total number of atoms/beads in the starting configuration. The second line is intentionally left blank. The bead information starts from the third using the following format:
```
molecule-ID bead-type x y z charge
```
For example, the first three beads in the example coordinate file all have molecule ID 0, Plum will consider them as a linear molecule of length 3 (currently, Plum cannot handle branched molecules, so all multi-bead molecules are considered linear).

1. Molecule ID should always start from 0.
2. The counterion information of a charged polymer molecule should always follow immediately after the polymer information as shown in the first example.

The format of the Plum topology files.
---