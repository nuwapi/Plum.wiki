Plum prints in eight output files:

1. [${prefix}_lastcrd.dat](#lastcrd).
2. [${prefix}_lasttop.dat](#lasttop).
3. [${prefix}_lastrhoZ.dat](#lastrhoZ).
4. [${prefix}_stat.dat](#stat).
5. [${prefix}_traj_a.xyz](#traj_a).
6. [${prefix}_traj_c.xyz](#traj_c).
7. [${prefix}_traj_n.xyz](#traj_n).
8. [${prefix}_traj_p.xyz](#traj_p).

and two backup files:

1. [${prefix}_lastcrd.dat2](#lastcrd2).
2. [${prefix}_lastrhoZ.dat2](#lastrhoZ2).

`$prefix` is a user defined string in the [input parameter setting file](Input-files#input_parm).

In grand canonical MC simulations, the Plum generated XYZ trajectory files will not be able to be visualized by [VMD](http://www.ks.uiuc.edu/Research/vmd/) because the number of atoms in each frame are not the same.

---
<a name="lastcrd"></a>
### ${prefix}_lastcrd.dat file.
The [Plum coordinate file](Input-files#input_crd) of the last frame of the simulation. This file can be directly used, along with its corresponding topology file, as the input for another Plum simulation.

---
<a name="lasttop"></a>
### ${prefix}_lasttop.dat file.
The [Plum topology file](Input-files#input_top) of the last frame of the simulation. This file can be directly used, along with its corresponding coordinate file, as the input for another Plum simulation.

---
<a name="lastrhoZ"></a>
### ${prefix}_lastrhoZ.dat file.
The density profiles for the polymer, cation (+ neutral beads) and anion along z direction. This file has 4 columns:
* Column 1: z positions in unit length. Plum calculates the average density of a species for every 0.02 unit length along z direction.
* Column 2: The z-dependent monomer densities of the polymers in the unit of 1/(unit length)^3.
* Column 3: The z-dependent densities of the cations and the neutral beads combined in the unit of 1/(unit length)^3. "Neutral beads" are neutral single bead molecules.
* Column 4: The z-dependent densities of the anions in the unit of 1/(unit length)^3.

In bulk, the density profiles along x, y and z are the same. This file is mostly for observing the system's behavior in the confined systems.

---
<a name="stat"></a>
### ${prefix}_stat.dat file.
The file that stores mostly the ensemble averages calculated for the simulation system. This file has a variable number of columns depends on the simulation input parameters, and the first line of this file explains what each column means. Here, I am listing all of the columns that may appear in this file:
* `#Step`: The current simulation step.
* `<PairEne>`: The ensemble average of the the short-range potential energy ("pair potential energy" is a name used in the source code). This column only appears if short-range potential is used.
* `<EwaldEne>`: The ensemble average of the Ewald potential energy. This column only appears if Ewald potential is used.
* `<BondEne>`: The ensemble average of the bond potential energy. This column only appears if bond potential is used.
* `<ExtPotEne>`: The ensemble average of the external potential energy. This column only appears if external potential is used.
* `<TotalEnergy>`: The ensemble average of the total energy. This column always appears.
* `NoOfMol`: The number of molecules in the system. This column only appears in grand canonical MC simulations.
* `<Density>`: The ensemble average of the total density of the system. This column only appears in grand canonical MC simulations.
* `<Pzz_LJ_ion>`: The ensemble average of the ion Lennard-Jones pressure component on the walls in the confined simulations.
* `<Pzz_LJ_pol>`: The ensemble average of the polymer Lennard-Jones pressure component on the walls in the confined simulations.
* `<Pzz_LJ_wal>`: The ensemble average of the wall-wall Lennard-Jones pressure component on the walls in the confined simulations.
* `<Pzz_EL_ion>`: The ensemble average of the ion electrostatic (Ewald) pressure component on the walls in the confined simulations.
* `<Pzz_EL_pol>`: The ensemble average of the polymer electrostatic (Ewald) pressure component on the walls in the confined simulations.
* `<Pzz_EL_wal>`: The ensemble average of the wall-wall electrostatic (Ewald) pressure component on the walls in the confined simulations.
* `<P>`: The osmotic pressure for the bulk system.
* `mu`: The chemical potential of the polymer chain (with/without counterions) for a system if chemical potential is calculated.
* `<|Rg|>`: The ensemble average of the radius of gyration of the polymers. If there is no polymer in the system, this value will be 0.
* `<|Rgx|>`: The ensemble average of the radius of gyration of the polymers along the x direction. If there is no polymer in the system, this value will be 0.
* `<|Rgy|>`: The ensemble average of the radius of gyration of the polymers along the y direction. If there is no polymer in the system, this value will be 0.
* `<|Rgz|>`: The ensemble average of the radius of gyration of the polymers along the z direction. If there is no polymer in the system, this value will be 0.
* `<ete>`: The ensemble average of the end to end distance of the polymers. If there is no polymer in the system, this value will be 0.
* `beadtrans`: The average acceptance probability of the translational MC move for single bead molecules.
* `comtrans`: The average acceptance probability of the center of mass translational MC move for polymers.
* `pivot`: The average acceptance probability of the pivot MC move for polymers.
* `crankshaft`: The average acceptance probability of the crankshaft MC move for polymers.
* `reptate`: The average acceptance probability of the reptation MC move for polymers.
* `insert`: The average acceptance probability of chain insertion in the grand canonical MC simulations.
* `delete`: The average acceptance probability of chain deletion in the grand canonical MC simulations.

---
<a name="traj_a"></a>
### ${prefix}_traj_a.xyz file.
The [XYZ](https://en.wikipedia.org/wiki/XYZ_file_format) formatted trajectory file for the **anions** in the simulation system. The trajectory file printing frequency is specified in the [input parameter setting file](Input-files#input_parm). This file will be empty if there is no anion in the system.

---
<a name="traj_c"></a>
### ${prefix}_traj_c.xyz file.
The [XYZ](https://en.wikipedia.org/wiki/XYZ_file_format) formatted trajectory file for the **cations** in the simulation system. The trajectory file printing frequency is specified in the [input parameter setting file](Input-files#input_parm). This file will be empty if there is no cation in the system.

---
<a name="traj_n"></a>
### ${prefix}_traj_n.xyz file.
The [XYZ](https://en.wikipedia.org/wiki/XYZ_file_format) formatted trajectory file for the **neutral beads** (single atom molecules) in the simulation system. The trajectory file printing frequency is specified in the [input parameter setting file](Input-files#input_parm). This file will be empty if there is no neutral bead in the system.

---
<a name="traj_p"></a>
### ${prefix}_traj_p.xyz file.
The [XYZ](https://en.wikipedia.org/wiki/XYZ_file_format) formatted trajectory file for the **polymers** (charged or neutral) in the simulation system. The trajectory file printing frequency is specified in the [input parameter setting file](Input-files#input_parm). This file will be empty if there is no polymer in the system.

---
<a name="lastcrd2"></a>
### ${prefix}_lastcrd.dat2 file.
The backup file for "${prefix}_lastcrd.dat" in case "${prefix}_lastcrd.dat" is corrupted.

---
<a name="lastrhoZ2"></a>
### ${prefix}_lastrhoZ.dat2 file.
The backup file for "${prefix}_lastrhoZ.dat" in case "${prefix}_lastrhoZ.dat" is corrupted.