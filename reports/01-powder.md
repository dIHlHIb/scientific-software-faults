# Inverting ZnO changes the calculated powder F² for 002

With the default Cu Kα parameters, GSAS-II gives **2243.2367** for ZnO 002 and **2292.3912** after inversion. This reproduces with the v5.11.2 source tag and main `ecf29b9`.

Both calculations list a single 002 row of multiplicity 2. Inverting the coordinates interchanges the two opposite reflections. They coincide in the powder pattern, so the per-reflection F² should be the same in both settings. A calculation from the four atoms in the cell using the tabulated scattering factors gives **2267.8139**. Restoring the commented powder expression in `StructureFactor2` gave that value for both inputs.

[Commit f7f540b](https://github.com/AdvancedPhotonSource/GSAS-II/commit/f7f540b) switched the powder calculation to the single-crystal expression because `Uniq` had been expanded. In `StructureFactor2` the inversion expansion is conditional on `SGInv`, which is false for this example.

Run this script in an empty directory.

```python
from GSASII import GSASIIscriptable as G2sc, defaultIparms
open("cu.instprm", "w").write("".join(defaultIparms.defaultIparms[0]))
for s in (1, -1):
    gpx = G2sc.G2Project(newgpx=f"zno{s}.gpx")
    h = gpx.add_simulated_powder_histogram("sim", "cu.instprm", 20, 110, 0.025)
    p = gpx.add_phase(phasename="ZnO", spacegroup="P 63 m c",
                      cell=[3.2495, 3.2495, 5.2069, 90, 90, 120], histograms=[h])
    for el, z in (("Zn", 0.0), ("O", 0.382)):
        p.add_atom(s/3, 2*s/3, s*z, el, el + "1", uiso=0.006)
    gpx.save()
    gpx.do_refinements([{}])
    print(s, [r[9] for r in h.reflections()["ZnO"]["RefList"] if tuple(r[:3]) == (0, 0, 2)])
```

AI tools were used to find and describe this issue. A second AI independently reran the example. No person has verified it by hand.
