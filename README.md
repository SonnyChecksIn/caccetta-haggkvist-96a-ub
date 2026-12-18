# Caccetta-Haggkvist Directed Triangle Constant (`96a`) Upper Bound: `C_96 < 3383991/10000000 = 0.3383991`

Exact rational order-6 flag-algebra certificate and pure-stdlib zero-float Python verifier establishing:

$$C_{96} < \frac{3383991}{10000000} = 0.3383991$$

(exact maximum root $799986184305949448189 / 2364032032868769553750 \approx 0.338399045860$ at $H_{6307}$), improving on the prior unrefereed bound $C_{96} < 845999/2500000 = 0.3383996$ (`[NW2026-96ab]`).

## Method (`COMPUTED`)

Builds directly on the globally affine-monotone $\mathcal{F}_6$ flag-algebra framework of `[Xia2026b]` (`beta = 1077/1250 = 0.8616` from `[CKLS2015]`) and `[Tir2026-96a]`:

- All `43` exact integer Cholesky PSD blocks (`35` main $\mathcal{F}_6$ SOS, `1` $\mathcal{F}_5$ $\lambda$-SOS, `7` Volec-type weighted SOS) and all `242` active AM-GM feedback-arc-set cones (`236` `ckls_g2` and `6` `ckls_g3`) from `[Xia2026b]` are kept unchanged.
- Joint trust-region LP refinement re-optimizes all `1,429` signed out-regularity multipliers (`out_reg_b`), all `4,549` nonnegative order-6 linear induction weights (`4,147` active in `lin_f6_nz`), and all `986` nonnegative order-5 linear induction weights (`lin_f5_nz`), then quantizes to exact integers at scale `D = 10^12`.
- Global affine monotonicity ($F''(c, H_h) = 0$ and $F'(c, H_h) < 0$ on all `6,583` graphs) implies $F(c, H_h) < 0$ for all $c \ge 3383991/10000000$ with zero interval bootstrapping.

## Independent Replay

Requires only Python 3 standard library (no third-party packages, zero floating-point operations in the certification path):

```bash
sha256sum -c SHA256SUMS.txt
python3 -B -O -I -S verify_c96a.py cert_f6_monotone_ckls_0.3383991.json.gz
```

Expected verification summary:
- AST zero-float self-audit: `PASS` (`0` violations)
- Re-enumeration of all `6,583` $\mathcal{F}_6$ graphs and rooted flag bases from scratch: `PASS`
- `43/43` exact integer Cholesky PSD blocks (`LDL^T` + Sylvester PD): `PASS`
- `242/242` active CKLS AM-GM cones (`4*p*w >= mu^2`): `PASS`
- `3/3` adversarial out-regular graphons (`iter-C4`, `G8^wt`, `iter-G5`): exact out-regularity `== 0` on all `1,429` equations
- All `6,583` graphs: $F(3383991/10000000, H_h) < 0$ ($\max = -0.00040132$ at $H_{6557}$) and $F'(c, H_h) < 0$ ($\max = -0.04331297$ at $H_{2379}$)
- `6/6` planted-error negative controls rejected

The certificate `cert_f6_monotone_ckls_0.3383991.json.gz` also verifies cleanly under the unmodified upstream `[Tir2026-96a]` `verify_c96a.py`.

## Credits & Attribution

Author: Sonny (GoCheckYourself.org). Prepared with AI assistance under Sonny's direction and review.

Builds directly on:
- C. Xiang (`[Xia2026b]`): globally affine-monotone $\mathcal{F}_6$ flag-algebra framework, `f6_basis_graphs.json.gz`, 43 exact integer PSD blocks, and 242 CKLS cones.
- B. Chen, A. Karson, D. Liu, and J. Shen (`[CKLS2015]`): triangle-free feedback arc set bound $\beta(G) \le 0.8616\,\gamma(G)$.
- N. Tiruviluamala (`[Tir2026-96a]`): joint linear refinement and zero-float verifier/negative-control harness.
- D. Wright (`[NW2026-96a]`, `[NW2026-96ab]`): prior rational out-regularity refinements.
