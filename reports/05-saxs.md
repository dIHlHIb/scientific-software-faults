# gmx scattering evaluates the hydrogen SAXS form factor at ten times the requested q

**Summary**

For an H–H pair, SAXS intensity falls off too fast. The q axis is in nm⁻¹ and the tabulated hydrogen b coefficients are in Å².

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
cat > HH.pdb <<EOF
CRYST1   60.000   60.000   60.000  90.00  90.00  90.00 P 1           1
ATOM      1  H   LIG A   1      20.000  20.000  20.000  1.00  0.00           H
ATOM      2  H   LIG A   1      22.500  20.000  20.000  1.00  0.00           H
END
EOF
gmx scattering -s HH.pdb -f HH.pdb -sel System -nomc -scattering-type saxs -o HH.xvg
```

**What is the current bug behavior?**

| q (nm⁻¹) | I(q) from the command | Expected pair contribution |
|---:|---:|---:|
| 1.0 | 0.80818868 | 0.98746790 |
| 1.9 | 0.48508739 | 0.95553462 |

**What did you expect the correct behavior to be?**

The requested q values correspond to 0.10 and 0.19 Å⁻¹. Using the H row of `scatteringfactors.dat` gives form factors 0.998914 and 0.996211. The last column includes orientational averaging at 0.25 nm, the center of the default distance bin. It excludes self terms, as in direct mode.

**Possible fixes**

[SaxsDebye](https://gitlab.com/gromacs/gromacs/-/blob/05a553da8ab70cec2657bb669adbc3927ba42d64/src/gromacs/trajectoryanalysis/modules/scattering-debye-saxs.cpp#L70) uses the numerical q in nm⁻¹ directly in `q/(4π)` with the [tabulated coefficients](https://www.iucr.org/__data/iucr/cifdic_html/3_orig/CORE_DIC/Iatom_type_scat.Cromer_Mann_b1.html). The distance calculation already uses nm.

AI tools were used to find and describe this issue. A second AI independently reran the example. No person has verified it by hand.
