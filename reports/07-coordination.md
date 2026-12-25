# [BUG] compute rdf uses the wrong central type for pair 2 1 in 2D

**Summary**

This is a 2D follow-up to #4491. In the example below, reversing the central and neighbor types leaves the coordination number unchanged. The same atomic positions in 3D gives the expected counts.

**LAMMPS Version and Platform**

`LAMMPS (30 Sep 2026 - Update 2)`, macOS 27.3, Apple M4, serial executable.

**Expected Behavior**

The [manual](https://docs.lammps.org/compute_rdf.html) defines the count per central atom of the first type. Each type 1 atom has one type 2 neighbor. The sole type 2 atom has four type 1 neighbors. The final coordination columns should therefore be 1 and 4.

**Actual Behavior**

The last row of `rdf2d.txt` is `30 2.95 0 1 0 1`. Changing to `dimension 3` and z bounds `-5 5` gives `30 2.95 0 1 0 4`.

**Steps to Reproduce**

Run `lmp -in in.rdf` with this input.

```
units lj
dimension 2
region b block 0 10 0 10 -0.5 0.5
create_box 2 b
create_atoms 2 single 5 5 0
create_atoms 1 single 6 5 0
create_atoms 1 single 4 5 0
create_atoms 1 single 5 6 0
create_atoms 1 single 5 4 0
mass * 1.0
pair_style zero 3.0
pair_coeff * *
compute r all rdf 30 1 2 2 1
fix o all ave/time 1 1 1 c_r[*] mode vector file rdf2d.txt
run 0
```

**Further Information, Files, and Links**

The input is also in `inputs/in.rdf`. In `ComputeRDF::compute_array()` on develop `7a663ca`, the 3D loop checks `rev[m]` when choosing the central count. The 2D loop still uses `icount[m]` for both orders.

AI tools were used to find and describe this issue. A second AI independently reran the example. No person has verified it by hand.
