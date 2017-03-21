Plum reads in three input files:
1. A parameter setting file.
2. A starting coordinate file.
3. A starting topology file.


The format of the Plum parameter setting files
---

The format of the Plum coordinate files.
---
The most basic Plum coordinate file takes the following format.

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
The first line is the total number of atoms/beads in the starting configuration. The second line is intentionally left blank. The bead information starts from the third line using the following format:
```
molecule-ID bead-type x y z charge
```

The molecule IDs have to be an integer. In example 1, the first three beads all have molecule ID 0, Plum will consider them as a linear molecule of length 3. Currently, Plum cannot handle branched molecules, so all multi-bead molecules are considered linear. The last three lines in example 1 are three individual molecules each containing 1 atom. In fact, example 1 represents a charged 3-mer and its 3 counterions.

Bead type can be any arbitrary string, only bead type `R` and `L` have predefined meaning to Plum (see example 2 below). The type of a bead determines the Lennard-Jones parameter to use for that bead in the Lennard-Jones combination rules. Once a bead type appears in the Plum coordinate file its corresponding Lennard-Jones parameters must be provided in the Plum parameter setting file.

All bead coordinates (x, y and z) will be wrapped to the center cell automatically in Plum, there is no need to use a "pre-wrapped" coordinate file. However, when simulation a z-direction confined system, the z coordinates of all beads must be within the box length in the z direction as is defined in the Plum topology file.

Example 2:
```
14

0  Z 1.0 0.0  0.0  1
1  Z 0.0 1.0  0.0  1
2  Z 1.0 0.0 10.0  1
3  Z 1.0 0.0 10.0  1
4  C 1.0 0.0  2.0 -1
5  C 0.0 1.0  2.0 -1
6  C 1.0 0.0  8.0 -1
7  C 1.0 0.0  8.0 -1
8  L 0.0 0.0  0.0 -1
8  P 0.0 2.0  0.0 -1
8  P 2.0 0.0  0.0 -1
9  P 1.5 1.0  1.2  1
10 P 3.1 0.2  0.9  1
11 P 0.5 2.6  2.5  1
```

1. Molecule ID should always start from 0.
2. The counterion information of a charged polymer molecule should always follow immediately after the polymer information as shown in the first example.
3. Surface sites should always be single bead molecules.
4. Multiple tabs and/or spaces are allowed between the bead information columns.
5. All bead charges should add up to 0.

The format of the Plum topology files.
---