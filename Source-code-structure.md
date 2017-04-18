### Source code directories
_src_
* main.cc
* _simulation_
  * simulation.cc and .h
* _force_field_
  * force_field.cc (parts: pressure.cc, cbmc.cc) and .h
  * potential_bond.cc and .h
  * potential_ewald.cc and .h
  * potential_ewald_coul.cc and .h
  * potential_external.cc and .h
  * potential_hard_sphere.cc and .h
  * potential_hard_wall.cc and .h
  * potential_pair.cc and .h
  * potential_spring.cc and .h
  * potential_truncated_lj.cc and .h
  * potential_truncated_lj_wall.cc and .h
  * potential_well_wall.cc and .h
* _molecules_
  * bead.cc and .h
  * molecule.cc and .h
* _utilities_
  * misc.cc and .h
  * constant.h

### Connections between objects
main.cc creates a `simulation` object and runs it.
* The `simulation` object creates an array of `molecule` objects and a `force_field` object.
  * A `molecule` object creates an array of `bead` objects.
  * A `force_field` object creates the the specific potential objects, e.g. `potential_ewald`, depends on which ones are requested.

### Inheritance
* The children of `potential_bond`: `potential_spring`.
* The children of `potential_ewald`: `potential_ewald_coul`.
* The children of `potential_external`: `potential_hard_wall`, `potential_truncated_lj_wall`, `potential_well_wall`.
* The children of `potential_pair`: `potential_hard_sphere`, `potential_truncated_lj`.