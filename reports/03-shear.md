# [BUG] fix deform leaves xz unchanged on a yz flip with fixed nonzero xy

**Summary**

When only yz is driven, a box flip changes the periodic geometry in this example.

**LAMMPS Version and Platform**

`LAMMPS (30 Sep 2026 - Update 2)`, macOS 27.3, Apple M4, serial executable.

**Expected Behavior**

At the final strain the unflipped vectors are `b = (3,10,0)` and `c = (0,5.5,10)`. The equivalent flipped vector `c − b` is `(−3,−4.5,10)`. The two boxes should give the same energy per atom.

**Actual Behavior**

| flip | xy | xz | yz | pe at step 10 | pe recomputed by run 0 |
|---|---:|---:|---:|---:|---:|
| no | 3 | 0 | 5.5 | 8.1357479 | 8.1381093 |
| yes | 3 | 0 | −4.5 | 8.3780298 | 8.3800791 |

Adding `xz delta 0.0` before `remap x` gives xz = −3 and a recomputed energy of 8.1381093 with `flip yes`.

**Steps to Reproduce**

Run `lmp -in in.flip -var f yes` and `lmp -in in.flip -var f no`. There is deliberately no time integrator. The final `run 0` reevaluates the energy after the last remap.

```
units lj
region b prism 0 10 0 10 0 10 3 0 4.5 units box
create_box 1 b
create_atoms 1 random 60 4711 NULL
mass 1 1.0
pair_style soft 2.5
pair_coeff 1 1 10.0
neigh_modify every 1 delay 0 check no
fix d all deform 1 yz delta 1.0 remap x flip ${f} units box
thermo_style custom step xy xz yz pe
run 10
unfix d
run 0
```

**Further Information, Files, and Links**

The input is also in `inputs/in.flip`. On develop `7a663ca`, the flip calculation subtracts xy from the proposed xz, but `FixDeform::pre_exchange()` assigns xz only when `dimflag[4]` is set. The example has constant xy and no xz style.

AI tools were used to find and describe this issue. A second AI independently reran the example. No person has verified it by hand.
