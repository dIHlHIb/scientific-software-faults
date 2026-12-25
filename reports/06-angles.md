# RetDistAngle returns 117.517° for bonds along a and c with β = 100°

With the v5.11.2 source tag and main `ecf29b9`, this P 1 example gives 90° at β = 90° and **117.517014°** at β = 100°. Both bonds are 1.5 Å long. They point along the positive a and c axes, so their angle should equal β in both cases.

```python
import math
from GSASII import GSASIIscriptable as G2sc
sg = G2sc.G2spc.SpcGroup("P 1")[1]
for beta in (90., 100.):
    ctl = dict(Factors=[1., 1.], AtomTypes=["Zn", "O"], BondRadii=[.9, .9], AngleRadii=[.9, .9])
    data = dict(SGData=sg, Cell=[5., 6., 15., 90., beta, 90., 450*math.sin(math.radians(beta))],
                OrigAtoms=[[0, "Zn1", "Zn", 0., 0., 0.]],
                TargAtoms=[[1, "O1", "O", .3, 0., 0.], [2, "O2", "O", 0., 0., .1]])
    labels, dist, ang = G2sc.G2strMain.RetDistAngle(ctl, data)
    print(beta, ang[0][0][2][0])
```

This example calls the routine directly without a project file. The [call to getAngSig](https://github.com/AdvancedPhotonSource/GSAS-II/blob/ecf29b9f3d6f193a13902cc807861cec62364955/GSASII/GSASIIstrMain.py#L1511) passes `Amat.T`. Passing `Amat`, as in the distance calculation, gave 90° and 100° in this test.

AI tools were used to find and describe this issue. A second AI independently reran the example. No person has verified it by hand.
