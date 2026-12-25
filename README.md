# Quasinormal modes at the Cauchy horizon and linear strong cosmic censorship for rotating de Sitter black holes

**Arhan Canli** (Quantavane). Preprint, version 1.1, 26 December 2026: [`paper/main.pdf`](paper/main.pdf). Not peer reviewed.

**Credit first.** That every subextremal, rotating Kerr-de Sitter black hole has scalar quasinormal modes that decay slowly enough (the inequality λ < κ₋ and Theorem 2 below; Bai also proved λ < κ₊) was proved in public before this paper by [Y. Sultan Abylkairov](https://github.com/OpenRSI-Foundation/physics-commons/issues/6290) and [X. Bai](https://github.com/OpenRSI-Foundation/physics-commons/issues/6310), both on 24 December 2026. The statement on generic smooth data was proved on 25 December by [M. Perreault](https://doi.org/10.5281/zenodo.25620982), with computer assistance, for ΛM² = 0.06 and spins a/M from 0.2571 to 1.02235. What this paper adds: Theorem 3, Corollary 4 for the whole family, and Theorem 5.

Inside a rotating black hole there is a second horizon, the Cauchy horizon, beyond which physics is no longer determined by the past. Strong cosmic censorship says that small generic disturbances destroy it. If the universe has a positive cosmological constant, disturbances outside the black hole die out fast, and it is not obvious that enough of them reach the inside.

Dias, Eperon, Reall and Santos found in 2018 ([arXiv:1801.09694](https://arxiv.org/abs/1801.09694)), with geometric optics, a plot and numerical computations, that censorship is respected for Kerr-de Sitter black holes: waves near the co-rotating photon orbit die out slowly enough. This paper is about proofs for linear, massless scalar waves.

## Results
Λ > 0, subextremal Kerr-de Sitter black hole with rotation a > 0 and horizons r₋ < r₊ < r_c. κ₋ and κ₊ are the surface gravities of the Cauchy horizon and of the event horizon. λ is the Lyapunov exponent of the co-rotating equatorial circular photon orbit: how fast nearby light rays leave it.

**Theorem 1.** λ < κ₊ < (r₋/r₊) κ₋. (For Kerr, Λ = 0: λ < κ₊ = (r₋/r₊) κ₋.)

**Theorem 2.** For every large azimuthal number m there is a quasinormal mode with frequency ω = m/b + (1 − i) λ/2 + O(1/m), where 1/b is the angular velocity of the orbit. This holds in the whole subextremal range.

**Theorem 3.** A quasinormal mode that is smooth at the Cauchy horizon has its frequency on one of two explicit lattices: ω = mΩ₊ − iNκ₊, or i[(ω − mΩ₋)/κ₋ + (ω − mΩ_c)/κ_c] = N, with an integer N. The modes of Theorem 2 are not on them for large m.

**Corollary 4.** The smooth initial data whose solution is in H¹_loc at a given open piece of the Cauchy horizon form a linear subspace of infinite codimension.

**Theorem 5.** For Myers-Perry-de Sitter black holes with equal spins λ < κ₋ holds in every odd dimension D ≥ 5. In D = 5 also λ < κ₊ < (r₋/r₊)² κ₋, and the statements about modes and data hold.

## What it means
The ratio that decides the question is β, the slowest decay rate outside divided by κ₋. Christodoulou's version of censorship needs β < 1/2 for such waves. The theorems give β ≤ λ/(2κ₋) < r₋/(2r₊) < 1/2 for every rotating black hole of this family.

## Limits
- Linear, massless scalar waves on a fixed black hole. **Not** the nonlinear Einstein equations, and not gravitational or electromagnetic waves. For these two, at the linear level, on intervals of the spin at ΛM² = 0.06 and on small rectangles of parameters, see the computer-assisted preprints of M. Perreault ([gravitational](https://doi.org/10.5281/zenodo.25620868), [electromagnetic](https://doi.org/10.5281/zenodo.25641774), 25 December 2026). For modes with large azimuthal number on every rotating subextremal black hole of the family see our [preprint on electromagnetic and gravitational perturbations](https://github.com/arhancanli/quantavane-kerr-de-sitter-gravitational-waves).
- Not charged black holes. There the conclusion is known to fail near extremality (Cardoso, Costa, Destounis, Hintz and Jansen, [arXiv:1711.10502](https://arxiv.org/abs/1711.10502)), also with rotation if the charge dominates (Casals and Marinho, [arXiv:2006.06483](https://arxiv.org/abs/2006.06483)).
- Smooth data only. For rough data see Dafermos and Shlapentokh-Rothman, [arXiv:1805.08764](https://arxiv.org/abs/1805.08764).
- One photon orbit only, the co-rotating equatorial one. The counter-rotating orbit can violate the inequality.
- For D ≥ 7 it is open whether the non-smooth part at the Cauchy horizon can vanish, and λ < κ₊ is supported by numbers only.
- How large m has to be is not known explicitly.

## Earlier work
The statement of Corollary 4, the criterion β < 1/2, the formulas for the orbit and the step from one mode to generic data are due to Dias, Eperon, Reall and Santos. Rahman, Chakraborty, SenGupta and Sen ([arXiv:1811.08538](https://arxiv.org/abs/1811.08538)) and Davey, Dias, Rodgers and Santos ([arXiv:2203.13830](https://arxiv.org/abs/2203.13830)) treated the black holes of Theorem 5 numerically. Hod ([arXiv:1803.05443](https://arxiv.org/abs/1803.05443)) derived the decay rate in the near-extremal limit. Dyatlov ([arXiv:1101.1260](https://arxiv.org/abs/1101.1260)) described the modes for slow rotation. Hintz ([arXiv:2112.14431](https://arxiv.org/abs/2112.14431)) found slowly decaying modes of another kind when ΛM² is small and the spin is not close to its maximum. The regularity threshold is due to Hintz and Vasy ([arXiv:1512.08004](https://arxiv.org/abs/1512.08004)). Miguel ([arXiv:2012.10455](https://arxiv.org/abs/2012.10455)) used a WKB expansion to ask whether these modes can be smooth at the Cauchy horizon; for these modes the expansion does not see the non-smooth part, which is exponentially small (Section 1.3 of the paper). In December 2026 the first two steps were proved for the whole family by Abylkairov (λ < κ₋, and modes with all overtones) and by Bai (λ < κ₊ < κ₋, and the modes of Theorem 2), and all steps for one mode on an interval of spins by Perreault; see the top of this page. Monodromy, which we use for Theorem 3, was used on these black holes before: by Carneiro da Cunha and Novaes ([arXiv:1508.04046](https://arxiv.org/abs/1508.04046)), by Novaes, Marinho, Lencsés and Casals ([arXiv:1811.11912](https://arxiv.org/abs/1811.11912)) and by Hollands, Ishibashi and Zahn ([arXiv:2608.02259](https://arxiv.org/abs/2608.02259)); the last paper contains tools of our proof, but the Cauchy horizon is not discussed there. Our proofs of the first two steps were found separately and use other arguments; we claim no priority for them. We have not found an earlier proof of Theorems 3 and 5, or of Corollary 4 for other black holes than those of Perreault. The search is described in Section 1.3 of the paper; it was limited, and one relevant paper was not accessible to us.

## Programs
The proofs are written out in the paper. They use a computer at one point: the signs of the coefficients of one polynomial in Theorem 5(a). Details are in `programs/README.txt`.

| Program | What it does |
|---|---|
| `photon_orbit_exact.py` | identities of the proof of Theorem 1, exact |
| `odd_dimensions_exact.py` | the certificate of Theorem 5(a) for all odd dimensions, exact |
| `photon_orbit_numeric.py` | independent numerical test of the inequalities, from the metric |
| `modes.py` | quasinormal modes compared with the formulas, numerical |

## Status
Not peer reviewed, and nobody outside the project has checked it. The proofs have not been formalized in a proof assistant. AI tools were used for assistance in all parts of this work: finding and writing the proofs, the programs, the literature search, the internal checks and the text. The author takes responsibility for the content.

## Changes
- **Version 1.1** (26 December 2026). Credit to Hollands, Ishibashi and Zahn and to Carneiro da Cunha and Novaes for the use of monodromy on these black holes, which version 1.0 did not mention. A paragraph after the proof of Corollary 4: the exceptional data are also Haar null, by an argument of Perreault. DOI of Perreault's electromagnetic paper. Link to our paper on electromagnetic and gravitational perturbations. The theorems, their proofs and the programs are unchanged.
- **Version 1.0** (26 December 2026).

## Licence
Copyright (c) 2026 Arhan Canli (Quantavane). Text: CC BY 4.0 (`LICENSE`). Programs: MIT (`LICENSE-CODE`).
