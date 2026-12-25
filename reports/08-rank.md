# VaR_Hist changes when the same equally weighted sample is repeated

In Riskfolio-Lib 8.0.0 with NumPy 2.5.5, this prints `[0.08, 0.02, 0.08]`. The same example with 7.4.1 and NumPy 2.2.6 printed `[0.08, 0.08, 0.08]`.

```python
import riskfolio as rp
x = [-.08, -.02] + [.01] * 18
print([rp.VaR_Hist(x * k) for k in (1, 6, 7)])
```

In all three samples, −0.08 and −0.02 each have probability 1/20 and 0.01 has probability 9/10. The result should be invariant under replication.

At the default `alpha=0.05`, the docstring uses `F(x) > alpha` and the [implementation](https://github.com/dcajasn/Riskfolio-Lib/blob/c710501582893bad08df3a9d02f804cb8bb8ef48/riskfolio/src/RiskFunctions.py#L393) accepts equality. Either convention should give a consistent answer. For 120 observations, the cumulative probability after six equal weights is `0.049999999999999996`, so the comparison first succeeds at observation seven.

AI tools were used to find and describe this issue. A second AI independently reran the example. No person has verified it by hand.
