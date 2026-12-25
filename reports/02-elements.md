# gmx scattering gives the H–H result for H–O, O–O and C–N

**Summary**

Changing the element assignments in a single PDB frame leaves the direct-mode SANS and SAXS curves unchanged in these four tests.

**GROMACS version**

2026.3-conda_forge, macOS 27.3 arm64, one process.

<details>
<summary>`gmx -quiet --version` with paths removed</summary>

```
:-) GROMACS - gmx, 2026.3-conda_forge (-:

Executable:   [path omitted]
Data prefix:   [path omitted]
Working dir:   [path omitted]
Command line:
  gmx -quiet --version

GROMACS version:     2026.3-conda_forge
Precision:           mixed
Memory model:        64 bit
MPI library:         thread_mpi
MPI version:         built in
OpenMP support:      enabled (GMX_OPENMP_MAX_THREADS = 128)
GPU support:         disabled
SIMD instructions:   ARM_NEON_ASIMD
CPU FFT library:     fftw-3.3.11
GPU FFT library:     none
Multi-GPU FFT:       none
TNG support:         enabled
Hwloc support:       disabled
Tracing support:     disabled
Colvars support:     enabled (version 2025-10-13)
CP2K support:        disabled
Torch support:       disabled
Plumed support:      enabled
C compiler:          arm64-apple-darwin20.0.0-clang Clang 19.1.7
C compiler flags:    -Wno-missing-field-initializers -O3 -DNDEBUG
C++ compiler:        arm64-apple-darwin20.0.0-clang++ Clang 19.1.7
C++ compiler flags:  -Wno-reserved-identifier -Wno-missing-field-initializers -Weverything -Wno-c++98-compat -Wno-c++98-compat-pedantic -Wno-source-uses-openmp -Wno-c++17-extensions -Wno-documentation-unknown-command -Wno-covered-switch-default -Wno-switch-enum -Wno-switch-default -Wno-extra-semi-stmt -Wno-weak-vtables -Wno-shadow -Wno-padded -Wno-reserved-id-macro -Wno-double-promotion -Wno-exit-time-destructors -Wno-global-constructors -Wno-documentation -Wno-format-nonliteral -Wno-used-but-marked-unused -Wno-float-equal -Wno-conditional-uninitialized -Wno-conversion -Wno-disabled-macro-expansion -Wno-unused-macros -Wno-unsafe-buffer-usage -Wno-cast-function-type-strict SHELL:-fopenmp=libomp -O3 -DNDEBUG
BLAS library:        External - detected on the system
LAPACK library:      External - detected on the system
```

</details>

**Steps to reproduce**

```sh
cat > HO.pdb <<EOF
CRYST1   60.000   60.000   60.000  90.00  90.00  90.00 P 1           1
ATOM      1  H   LIG A   1      20.000  20.000  20.000  1.00  0.00           H
ATOM      2  O   LIG A   1      22.500  20.000  20.000  1.00  0.00           O
END
EOF
gmx scattering -s HO.pdb -f HO.pdb -sel System -nomc -o HO.xvg
```

Read the first data row. For controls, change both the atom names and the final element fields to H/H, O/O or C/N. For SAXS add `-scattering-type saxs`.

**What is the current bug behavior?**

All four pairs give SANS `I(0) = 13.99208832` and SAXS `I(0) = 0.99990600`.

**What did you expect the correct behavior to be?**

Direct mode counts this pair once and excludes self terms. Using the coherent lengths in `scatteringfactors.dat`, the SANS pair contribution at zero q is −21.7067 for H–O, 13.9921 for H–H, 33.6748 for O–O and 62.2066 for C–N.

**Possible fixes**

In [getIsotopes](https://gitlab.com/gromacs/gromacs/-/blob/05a553da8ab70cec2657bb669adbc3927ba42d64/src/gromacs/trajectoryanalysis/modules/isotope.cpp#L502), the first `atoms->nr` entries default to `Isotope::H`. The parsed values are appended after those entries, outside the range used by the atom indices.

AI tools were used to find and describe this issue. A second AI independently reran the example. No person has verified it by hand.
