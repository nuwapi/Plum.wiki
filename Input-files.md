Plum reads in three input files:
1. [Parameter setting file](#input_parm).
2. [Starting coordinate file](#input_crd).
3. [Starting topology file](#input_top).

The coordinate and topology files are specified in the parameter setting file, and Plum is executed by `plum-binary < parameter-setting-file` (see [readme](https://github.com/nuowang/Plum/blob/master/README.md#runing-examples)). See the sections below for the detailed descriptions of these files.

---
<a name="input_parm"></a>
### The format of the Plum parameter setting files

Every line in the Plum parameter setting file has the format `flag input-parameter`. **The flags are only for human readability and will not be interpreted by Plum**. There can be any number of spaces between the flag and the input parameter and there should be no space within a flag or after the input parameter. The Plum parameter setting file contains several sections, the sections and every line in the sections **have to appear in the specified order** that we will be describing below.

#### Section 1 [required fields]: basic simulation information.
```
input_coordinate_file        input_crd.dat
input_topology_file          input_top.dat
prefix_of_output_file_names  output
total_simulation_steps       1000000000
equilibration_steps          1000
sampling_frequency           100
sampling_print_frequency     1000
trajectory_print_frequency   10000
PBC_dimensions               2
beta_(1/kBT)                 1
MC_move_size_in_unit_length  2
calc_chem_pot                0
number_of_surface_sites      8
number_of_surf_counterions   0
number_of_grafted_chains     2
number_of_grafted_counterion 24
prob_b_bead_translation      0.95
prob_p_COM_translation       0.0
prob_p_pivot                 0.05
prob_p_crankshaft            0.0
prob_p_random_reptation      0.0
vp_bin_resolution_in_ul      100
bead_size_virial_pressure    1
```
The explanations for some of the parameters in section 1 are given below.<br>
* `equilibration_steps`: The ensemble averages, such as pressure, will not be calculated before the equilibration steps are completed.
* `sampling_frequency`: How often ensemble averages are calculated.
* `PBC_dimensions`: The number of periodic dimensions of the system. The only allowed values are **3 for bulk** and **2 for confined**. When running a confined simulation, z is always used as the confined dimension.
* `beta_(1/kBT)`: It is highly recommended that you use 1 for the value of beta for dimensionless simulations.
* `MC_move_size_in_unit_length`: Determines how much a molecule is translated or rotated in each MC move. It is recommended to use a value on the same scale as the diameter of your bead/monomer.
* `calc_chem_pot`: A boolean number. 1 for calculating chemical potential using Widom insertion, **this cannot be used together with grand canonical simulation**; 0 for not calculating chemical potential.
* `number_of_surface_sites`: The number of fixed surface sites.
* `number_of_surf_counterions`: The number of counterions used for the fixed surface sites.
* `number_of_grafted_chains`: The number of grafted chains. The grafted chains will not be deleted by the grand canonical routines.
* `number_of_grafted_counterion`: The number of counterions for grafted chains, they also will not be deleted by grand canonical routines.<br>
**Please refer to the Plum coordinate file section for how to specify surface sites and grafted chains properly.**
* `prob_b_bead_translation`: The probability to perform a translational MC move for a single-bead molecule, e.g. an ion.
* `prob_p_COM_translation`: The probability to perform a center of mass translational MC move for a multi-bead molecule.
* `prob_p_pivot`: The probability to perform a pivot MC move for a linear multi-bead molecule.
* `prob_p_crankshaft`: The probability to perform a crankshaft MC move for a linear multi-bead molecule (this move is current not up to date with all the other Plum functionalities, use with caution!).
* `prob_p_random_reptation`: The probability to perform a reptation MC move for a linear multi-bead molecule.<br>
**Note that the above five probability parameters should add up to 1!**
* `vp_bin_resolution_in_ul` and `bead_size_virial_pressure` are deprecated parameters for an older pressure calculation routine, please ignore them and leave them as is.

#### Section 2 [required fields]: force field and grand canonical MC information.
```
use_short_range_potential    1
use_Ewald_potential          1
use_bond_potential           0
use_rigid_bond               1
use_angle_potential          0
use_dihedral_potential       0
use_external_potential       1
use_grand_canonical_MC_move  1
```
The explanations for the parameters in section 2 are given below.
* `use_short_range_potential`, `use_Ewald_potential`, `use_bond_potential` and `use_external_potential`: Boolean numbers. 1 for using the specified potential, 0 for not using the specific potential. **NOTE: The use of an external potential identifies the simulation as a confined simulation (as opposed to bulk), flags like `PBC_dimensions` and `use_dipole_correction` have to be changed accordingly.**
* `use_rigid_bond`: A deprecated boolean parameter that has lost its meaning. Please always provide 1 for this parameter.
* `use_angle_potential` and `use_dihedral_potential`: Placeholder boolean parameters since the angle and dihedral angle potentials have not been developed for Plum. **Please always provide 0 for these parameters**.
* `use_grand_canonical_MC_move`: A boolean number. 1 for performing grand canonical MC simulation, 0 for performing canonical MC simulation.

**NOTE: For every functionality that is selected (given value 1) in section 2, the corresponding parameters for that functionality have to be specified in section 3 and in the exact same order as the order of their appearances described below.**

#### Section 3 [optional fields]
##### Parameters required if `use_grand_canonical_MC_move` is set to 1.
```
chemical_potential_in_kT     -19
deBroglie_prefactor          1
GCMC_move_frequency          100
chain_length                 1
bead_charge_in_e             -1
bead_type                    P
no_of_CBMC_trials            10
```
* `chemical_potential_in_kT`: The chemical potential for the polymer or ion to be inserted/deleted in an infinite bulk phase. This chemical potential is defined in the book by [Frenkel and Smit](https://www.amazon.com/Understanding-Molecular-Simulation-Second-Computational/dp/0122673514/) Eq. (5.6.5).
* `deBroglie_prefactor`: The cube of the [thermal de Broglie wavelength](https://en.wikipedia.org/wiki/Thermal_de_Broglie_wavelength), usually set to 1.
* `GCMC_move_frequency`: How often a grand canonical MC move is performed compared to a translational or rotational MC move. An input value X means performing 1 GCMC move every X MC moves.
* `chain_length`: The length of the polymer chain to be inserted/deleted. Length 1 means neutral spheres or ions.
* `bead_charge_in_e`: The charge on a bead in the chain. The current implementation assigns this value to every bead in the chain. If this value is not 0, the chain along with its counterions will be inserted/deleted together.
* `bead_type`: A short string made of letters and no space, e.g. "P" or "Pol", to identify the bead type. This string controls what short-range potential parameters to be assigned to the inserted/deleted chains. In the current implementation, both the chain and its counterions have the same type.
* `no_of_CBMC_trials`: The number of configurational-bias MC (CBMC) trials. It has to be a positive integer, if set to 1 Plum performs unbiased random insertion. The theory behind CBMC chain insertion/deletion can be found in [B. Smit. Molecular Physics. 1995. 85(1): 153-172.](https://infoscience.epfl.ch/record/200758/files/smi952.pdf).

##### Parameters required if `use_short_range_potential` is set to 1.

Currently, Plum has two types of short-range potentials, the **hard sphere potential** and the **12-6 Lennard-Jones potential**.  Only one short-range potential can be used in a simulation. Include the following lines if you choose the hard sphere potential:
```
short_range_potential_type   HardSphere
bead_type_1                  A
radius_for_bead_type_1       1.25
bead_type_2                  BB
radius_for_bead_type_2       1.25
bead_type_3                  Cat
radius_for_bead_type_3       1.25
end_flag                     end
```
* `short_range_potential_type`: The name for the short-range potential. Currently, only "**HardSphere**" and "**TruncatedLJ**" are legitimate options. **Note that "HardSphere" is not compatible with pressure calculations**.
* `bead_type` and `radius_for_bead_type`: In the above demonstrated manner, list ALL of the bead types that appear in the simulation followed by the hard sphere radius of that bead type. Radii are in unit length.
* `end_flag`: Be sure to include the end flag exactly as what is shown above to inform Plum to move on to the parameters for the next potential.

Include the following lines if you choose the Lennard-Jones potential:
```
short_range_potential_type   TruncatedLJ
LJ_cutoff                    10
bead_type_1                  A
sigma_for_bead_type_1        2.22724679535
epsilon_for_bead_type_1      0.1
bead_type_2                  BB
sigma_for_bead_type_2        2.22724679535
epsilon_for_bead_type_2      0.1
end_flag                     end
```
* `LJ_cutoff`: A real number in unit length. A cutoff smaller than 0 means using only the **repulsive Lennard-Jones**. A cutoff equal to or bigger than 0 means only calculating the Lennard-Jones interactions if the distance between the centers of two atoms is smaller than the cutoff.
* `bead_type`, `sigma_for_bead_type` and `epsilon_for_bead_type`: Similar to the hard sphere case, list ALL of the bead types that appear in the simulation followed by the sigma and epsilon Lennard-Jones parameters for that bead type. Plum calculates the Lennard-Jones interactions between two beads using the [mixing rules](https://en.wikipedia.org/wiki/Combining_rules#Combining_rules_for_the_Lennard-Jones_potential). **The sigma value can be converted to the diameter of a bead (energy minimum) by d = 2^(1/6)sigma**, e.g. for a bead of diameter 2.5, the sigma value should be 2.22724679535. Sigmas are in unit length, epsilons are in kT.
* `end_flag`: Be sure to include the end flag.

##### Parameters required if `use_Ewald_potential` is set to 1.

```
Ewald_potential_type         Coul
Bjerrum_length               7
dielectric_constant          80
Ewald_alpha                  0.001
use_dipole_correction        1
```
* `Ewald_potential_type`: Currently, Plum only calculate electrostatic interactions using Ewald summation. "**Coul**" is the only legitimate option for this flag.
* `Bjerrum_length`: A real number in unit length. If angstrom is considered as the unit length, a value of 7 represents room temperature.
* `dielectric_constant`: The unitless dielectric constant of matter. A value of 80 represents water.
* `Ewald_alpha`: The alpha parameter used in Ewald summation, its introduction can be found in the book by [Frenkel and Smit](https://www.amazon.com/Understanding-Molecular-Simulation-Second-Computational/dp/0122673514/) page 294.
* `use_dipole_correction`: A boolean number. Please use 0 (do not include dipole correction) for bulk simulations and 1 (include dipole correction) for confined simulations. The form of the dipole correction can be found in the book by [Frenkel and Smit](https://www.amazon.com/Understanding-Molecular-Simulation-Second-Computational/dp/0122673514/) Eq. (12.4.5).

##### Parameters required if `use_bond_potential` is set to 1.

```
bond_potential_type          Spring                                           
bond_strength                5                                                
eq_bond_length               2.5                                              
```
* `bond_potential_type`: Currently, only [harmonic potential](https://en.wikipedia.org/wiki/Harmonic_oscillator) is implemented for bond potential and "**Spring**" is the only legitimate option for this flag.
* `bond_strength`: The bond strength constant k in kT/(unit length)^2.
* `eq_bond_length`: The bond length as the resting position/energy minimum in unit length.


##### Parameters required if `use_rigid_bond` is set to 1.

This is a mostly deprecated option, it was developed for simplifying the MC moves of polymers of fixed bond lengths. Please always provide 1 for `use_rigid_bond` and include the following line in section 3. If flexible bonds are requested, they will overwrite the rigid bond option.
```
rigid_bond_length            2.5
```
* `rigid_bond_length`: The bond length or segment length of your polymer in unit length.

##### Parameters required if `use_external_potential` is set to 1.

Currently, to confine the molecules within a slit along z, Plum applies two walls at z=0 and z=z_box_length. The walls each exerts a uniform confining potential to the molecules in between. This confining potential can either be a **hard potential** or a **[9-3 Lennard-Jones potential](http://www.sklogwiki.org/SklogWiki/index.php/9-3_Lennard-Jones_potential)**.

Include the following lines if you choose to use the hard potential:
```
external_potential_type      HardWall
bead_type_1                  A
radius_for_bead_type_1       1.25
bead_type_2                  BB
radius_for_bead_type_2       1.25
end_flag                     end
```
* `external_potential_type`: Only "**HardWall**" and "**TruncatedLJWall**" are legitimate options. **Note that "HardWall" is not compatible with chain grafting and pressure calculations**.
* `bead_type` and `radius_for_bead_type`: List ALL of the bead types that appear in the simulation followed by the radius of each bead type in unit length.
* `end_flag`: Be sure to include the end flag.

Include the following lines if you choose to use the Lennard-Jones potential:
```
external_potential_type      TruncatedLJWall
LJ_cutoff                    -1
wall_sigma                   0.99212565748
wall_epsilon                 0.1
bead_type_1                  A
sigma_for_bead_type_1        0.99212565748
epsilon_for_bead_type_1      0.1
bead_type_2                  BB
sigma_for_bead_type_2        0.99212565748
epsilon_for_bead_type_2      10
end_flag                     end
```
* `LJ_cutoff`: A real number in unit length. A cutoff smaller than 0 means using only the repulsive Lennard-Jones. A cutoff equal to or bigger than 0 means only calculating the Lennard-Jones interactions if the shortest distance between the atom center and the wall is smaller than the cutoff.
* `wall_sigma` and `wall_epsilon`: Deprecated functions that are no longer in use. While they have to be included here, the actual input values do not matter.
* `bead_type`, `sigma_for_bead_type` and `epsilon_for_bead_type`: List ALL of the bead types that appear in the simulation followed by the sigma and epsilon Lennard-Jones parameters for that bead type. Plum does not use the mixing rules for 9-3 Lennard-Jones interactions. **The sigma value can be converted to the radius of a bead (energy minimum) by r = 2^(1/3)sigma**, e.g. for a bead of radius 1.25, the sigma value should be 0.99212565748. Sigmas are in unit length, epsilons are in kT.
* `end_flag`: Be sure to include the end flag.

**NOTE: For any bead that has type "R" or "L" (special types for the "grafted" beads), the external potential will automatically apply the repulsive part of the 9-3 Lennard-Jones potential (ignoring cutoff) plus a [FENE potential](http://lammps.sandia.gov/doc/bond_fene.html) to prevent the bead from leaving the right (z=z_box_length) or the left (z=0) wall.** "FENE" potential here refers only to the first term in the above reference, and the K and R0 parameters are set to be 1 and 3r in the Plum source code, r being the radius of a bead.

---
<a name="input_crd"></a>
### The format of the Plum coordinate files

A basic Plum coordinate file takes the following format:

**Example 1**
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

The molecule IDs have to be sequential positive integers starting from 0. In example 1, the first three beads all have molecule ID 0, Plum will consider them as a linear molecule of length 3 (currently, Plum cannot handle branched molecules, all multi-bead molecules are considered linear). The last three lines in example 1 are three individual molecules each containing 1 atom. In fact, example 1 represents a negatively charged 3-mer and its 3 counterions. It is important to note that **the information of the counterions of a polymer must always immediately follow the polymer information** as shown in example 1. In reality, counterions are free to interact with any of the polymers in the system, and restricting the coordinate file format in this way is solely for purpose of easy manipulation of coordinate data arrays in the grand canonical simulation routines.

Bead type can be any arbitrary string of letters with no space. Only bead types "R" and "L" have predefined meaning to Plum (see the parameter setting file section and example 2). The type of a bead determines the short-range and external potential parameters to use for that bead. Once a bead type appears in the Plum coordinate file its corresponding potential parameters must be provided in the Plum parameter setting file.

All bead coordinates (x, y and z) will be wrapped to the center cell automatically in Plum, there is no need to use a "pre-wrapped" coordinate file. However, when simulating a z-direction confined system, the z coordinates of all of the beads must stay within the box length in the z direction, which is defined in the Plum topology file. The total charge for all beads must sum up to 0. And last, multiple tabs and/or spaces are allowed between the bead information columns.

Plum also allows users to simulate confined systems with charged and/or Lennard-Jones surface sites, and an example of the coordinate file of a confined system with surface sites is given below.

**Example 2**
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

The coordinate file for the confined system is very similar to that of the bulk system, except that the following information has to appear at the beginning of the coordinate file **in the specified order: surface sites, surface site counterions, grafted chains, grafted chain counterions**. Note that, all grafted chains should appear together before all of their counterions instead of the previously mentioned chain-counterions-chain-counterions ordering. This rule only applies to grafted chains! On top of this, the number of surface sites, surface site counterions, grafted chains and grafted chain counterions must be provided in the Plum parameter setting file (see the section for parameter setting file above). All surface sites must be single bead molecules each having their unique molecule ID. In example 2, the first 4 beads are surface sites and the second 4 beads are the surface site counterions.

Plum allows polymer chain grafting through the use of bead type. Beads having type "L" will be grafted to the left z plate (z=0), and beads having type "R" will be grafted to the right z plate (z=z_box_length). Grafting is realized by applying a repulsive Lennard-Jones potential and a FENE potential (see parameter setting file section) between the plate and the beads to be grafted. **Grafting should always be used with the "TruncatedLJWall" external potential and not with the "HardWall" external potential.** Example 2 describes an end-grafted 3-mer on the left plate, but in general, arbitrary number of monomers in a polymer can be grafted as long as the correct bead types are set.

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

All of the parameters in the topology file are explained by the flags before them. A few things to note are, first, the box lengths are in unit length. Second, the flags, such as `TotNoOfBeads:`, must be present but their contents are solely for human readability. The topology information must be given in the order shown above and Plum will only read the second value from row 1 to 5. Third, currently, Plum does not use bond, angle and dihedral angle information, please leave those field as what is shown in the example. These fields are placeholders for the future implementations in Plum.