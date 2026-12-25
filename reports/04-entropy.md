# gmx anaeig -entropy drops the six largest covar modes and ignores -nevskip

**Summary**

`gmx covar` writes descending eigenvalues. The help for `-nevskip` describes removing near-zero modes from fitting. Here those modes are at the end of the file.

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

In `inputs/` (`04-ref.pdb`, `04-traj.pdb`: six synthetic atoms, 400 frames) run

```sh
echo 0 0 | gmx covar -s 04-ref.pdb -f 04-traj.pdb -o eigenval.xvg -v eigenvec.trr -xvg none
for n in 0 6 12 18; do
    gmx anaeig -v eigenvec.trr -eig eigenval.xvg -s 04-ref.pdb -entropy -temp 300 -nevskip "$n"
done
```

**What is the current bug behavior?**

All four settings give **20.1489** (Schlitter) and **16.2243** (quasiharmonic) J/(mol K). Those values match using entries 7–18. The first eigenvalue is 0.00327578 nm² and the last six have absolute values below 1.5 × 10⁻¹⁰ nm².

**What did you expect the correct behavior to be?**

With `-nevskip 6`, retaining entries 1–12 gives **70.3391** and **64.8774** J/(mol K) under the tool’s unit-mass convention. With `-nevskip 12`, retaining entries 1–6 gives **50.1902** and **48.6530**.

**Possible fixes**

[anaeig](https://gitlab.com/gromacs/gromacs/-/blob/05a553da8ab70cec2657bb669adbc3927ba42d64/src/gromacs/gmxana/gmx_anaeig.cpp#L1265) parses `nskip` but passes both full arrays. Both [entropy helpers](https://gitlab.com/gromacs/gromacs/-/blob/05a553da8ab70cec2657bb669adbc3927ba42d64/src/gromacs/gmxana/thermochemistry.cpp#L184) start at index 6 for this call. The issue here is mode selection, separate from the frequency conversion discussed in #5041.

AI tools were used to find and describe this issue. A second AI independently reran the example. No person has verified it by hand.
