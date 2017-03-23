Plum reads in three input files:
1. [Parameter setting file](#input_parm).
2. [Starting coordinate file](#input_crd).
3. [Starting topology file](#input_top).

The coordinate and topology files are specified in the parameter setting file, and Plum is executed by `plum-binary < parameter-setting-file` (see [readme](https://github.com/nuowang/Plum/blob/master/README.md#runing-examples)). See the sections below for the detailed descriptions of these files.

---
<a name="input_parm"></a>
### The format of the Plum parameter setting files


---
<a name="input_crd"></a>
### The format of the Plum coordinate files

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

The molecule IDs have to be sequential positive integer starting from 0. In example 1, the first three beads all have molecule ID 0, Plum will consider them as a linear molecule of length 3. Currently, Plum cannot handle branched molecules, so all multi-bead molecules are considered linear. The last three lines in example 1 are three individual molecules each containing 1 atom. In fact, example 1 represents a negatively charged 3-mer and its 3 counterions. It is important to note that the information of the counterions of a polymer must always immediately follow the polymer information as shown in example 1. In reality, counterions are free to interact with any of the polymers in the system, and restricting the coordinate file format in this way is solely for purpose of easy manipulation of coordinate data arrays in the grand canonical simulation routines.

Bead type can be any arbitrary string, only bead types `R` and `L` have predefined meaning to Plum (see example 2 below). The type of a bead determines the Lennard-Jones parameter to use for that bead in the Lennard-Jones combination rules. Once a bead type appears in the Plum coordinate file its corresponding Lennard-Jones parameters must be provided in the Plum parameter setting file.

All bead coordinates (x, y and z) will be wrapped to the center cell automatically in Plum, there is no need to use a "pre-wrapped" coordinate file. However, when simulating a z-direction confined system, the z coordinates of all of the beads must be within the box length in the z direction, which is defined in the Plum topology file. The total charge for all beads must sum up to 0. And last, multiple tabs and/or spaces are allowed between the bead information columns.

Plum also allows users to simulate confined systems with charge and/or Lennard-Jones surface sites, and an example of the coordinate file of a confined system is given below.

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

The coordinate file for the confined system is very similar to that of the unconfined system, except that the following information has to appear at the beginning of the coordinate file in the specified order: surface sites, surface site counterions, grafted chains, grafted chain counterions. Note that all grafted chains should appear together before all of their counterions instead of in the previously mentioned chain-counterions-chain-counterions ordering, this rule only applies to grafted chains. On top of this, the number of surface sites, surface site counterions, grafted chains and grafted chain counterions must be provided in the Plum parameter setting file (see the section for parameter setting file above). All surface sites must be single bead molecules each having their unique molecule ID. In example 2, the first 4 beads are surface sites and the second 4 beads are the surface site counterions.

Plum also allows polymer chain grafting through the use of bead type. Beads having type `L` will be grafted to the left z plate (z=0), and beads having type `R` will be grafted to the right z plate (z=box length in the z direction). Grafting is realized by applying a Lennard-Jones potential between the plate and the beads to be grafted and the grafting Lennard-Jones potentials must be set in the parameter setting file just like other bead types, so user has control over how strong the grafting is. Example 2 describes an end-grafted 3-mer on the left plate, but in general, arbitrary number of monomers in a polymer can be grafted as long as the correct bead types are set.

---
<a name="input_top"></a>
### The format of the Plum topology files

The Plum topology file takes the following format.

```
TotNoOfBeads: 64
TotNoOfMolec: 34
Box_Length_X: 100
Box_Length_Y: 100
Box_Length_Z: 20
bonds:
-1
angles:
-1
diheds
-1
```

All of the entries in the topology file are explained by the flags before them. A few things to note are, first, the box lengths are unitless, but their scales should be consistent with your bead radius and bond length. Second, the flags, such as `TotNoOfBeads:`, must be present but their contents are solely for human readability. The topology information must be given in the order shown above and Plum will only read the second value from row 1 to 5. Third, currently, Plum does not use bond, angle and dihedral angle information, please leave those field as what is shown in the example. These fields are placeholders for the future implementations in Plum.