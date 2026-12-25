# Eight reproducible faults in scientific software

Each report gives a small input, what the program returns, what it should return, and where in the source the difference arises. All eight were still present in the development source of each project checked on 25 December 2026.

| Report | Software | What goes wrong | Upstream |
|---|---|---|---|
| [01](reports/01-powder.md) | GSAS-II | Inverting ZnO changes the calculated powder F² of 002: 2243.24 against 2292.39; the right value for both is 2267.81 | [#393](https://github.com/AdvancedPhotonSource/GSAS-II/issues/393) |
| [02](reports/02-elements.md) | GROMACS `gmx scattering` | Changing the elements leaves the curve unchanged: H–O, O–O and C–N all give the H–H result | not filed |
| [03](reports/03-shear.md) | LAMMPS `fix deform` | A yz box flip with fixed nonzero xy does not update xz; the energy per atom changes from 8.138 to 8.380 | not filed |
| [04](reports/04-entropy.md) | GROMACS `gmx anaeig -entropy` | Leaves out the six largest modes instead of the near-zero ones; `-nevskip` has no effect (20.1 instead of 70.3 J/(mol K)) | not filed |
| [05](reports/05-saxs.md) | GROMACS `gmx scattering` | X-ray form factors are evaluated at ten times the requested q | not filed |
| [06](reports/06-angles.md) | GSAS-II `RetDistAngle` | A bond angle of 100° in a monoclinic cell is returned as 117.5° | [#394](https://github.com/AdvancedPhotonSource/GSAS-II/issues/394) |
| [07](reports/07-coordination.md) | LAMMPS `compute rdf` | In 2D the coordination number for a reversed type pair uses the wrong central type: 1 instead of 4. A 3D case was fixed in [#4491](https://github.com/lammps/lammps/issues/4491) | not filed |
| [08](reports/08-rank.md) | Riskfolio-Lib `VaR_Hist` | Repeating the same sample six times changes its value at risk from 8 % to 2 % | [#302](https://github.com/dcajasn/Riskfolio-Lib/issues/302) |

If you use one of these functions, run the example of its report with your version first; the versions tested are named there.

## Scope and limits

- The numbers hold for the versions and small examples named in each report. They do not measure how far any published result is affected.
- For GROMACS the runs used release 2026.3; its development source was compared, not built. For LAMMPS the two current source files were compiled against the release library. GSAS-II and Riskfolio-Lib were run from the development source as well.
- Public trackers and forums were searched for earlier reports on 25 December 2026 and none of the same fault was found. Some GROMACS discussion pages could not be read. Report 07 is the remaining 2D case of a known 3D fault.
- No corrected version is offered here. The reports name the source lines; the fix belongs to each project.
- "Not filed" means that we have not reported it in the project's own tracker. Anybody who has checked a report may file it there.

## How this was made

AI systems found the faults, wrote the examples and wrote the text. Two further AI reviews reproduced all eight independently, working out the expected values by other means. No person has verified them by hand.

Text: CC BY 4.0. Input files: MIT.
