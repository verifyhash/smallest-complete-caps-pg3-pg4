# New Upper Bounds on the Smallest Complete Caps $t_2(4, q)$ and $t_2(3, q)$ in Projective Spaces $\mathrm{PG}(4, q)$ and $\mathrm{PG}(3, q)$

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25141804.svg)](https://doi.org/10.5281/zenodo.25141804)

Explicit, machine-verified complete $n$-caps in finite projective spaces $\mathrm{PG}(N, q)$ that tighten five published upper bounds on the minimum complete-cap size $t_2(N, q)$ for $(N, q) \in \{(4, 17), (4, 19), (4, 23), (3, 61), (3, 71)\}$.

## Main Results

A **$k$-cap** in $\mathrm{PG}(N, q)$ is a set $K$ of $k$ projective points, no three of which are collinear. A cap $K$ is **complete** if it is not properly contained in any $(k+1)$-cap, equivalently if every point $x \in \mathrm{PG}(N, q) \setminus K$ lies on at least one secant line spanned by two distinct points of $K$. The minimum size of a complete cap in $\mathrm{PG}(N, q)$ is denoted $t_2(N, q)$.

Every explicit point set below establishes a strict improvement over the published upper bounds of Bartoli, Davydov, Kreshchuk, Marcugini, and Pambianco (`arXiv:1610.09656`, Tables 2 and 4; *Ars Combinatoria* **147** (2019), 87–96), which in turn improved earlier tables of Davydov–Faina–Marcugini–Pambianco (*J. Geometry* **94**, 2009), Faina–Pasticci–Schmidt (*Ars Combinatoria* **105**, 2012), and Platoni (*J. Algebra Appl.* **13**, 2014):

| Space | $|\mathrm{PG}(N, q)|$ | Prior Upper Bound | **New Upper Bound** | **Delta** | Prior Record Source | Explicit Witness |
|---|---:|---:|---:|---:|---|---|
| `PG(4, 17)` | 88,741 | 254 | **251** | **-3** | BDKMP 2016 Table 4 (arXiv:1610.09656) | [`caps/pg4_q17_k251.txt`](caps/pg4_q17_k251.txt) |
| `PG(4, 19)` | 137,561 | 309 | **303** | **-6** | BDKMP 2016 Table 4 (arXiv:1610.09656) | [`caps/pg4_q19_k303.txt`](caps/pg4_q19_k303.txt) |
| `PG(4, 23)` | 292,561 | 425 | **417** | **-8** | BDKMP 2016 Table 4 (arXiv:1610.09656) | [`caps/pg4_q23_k417.txt`](caps/pg4_q23_k417.txt) |
| `PG(3, 61)` | 230,764 | 229 | **228** | **-1** | BDKMP 2016 Table 2 (arXiv:1610.09656) | [`caps/pg3_q61_k228.txt`](caps/pg3_q61_k228.txt) |
| `PG(3, 71)` | 363,024 | 273 | **272** | **-1** | BDKMP 2016 Table 2 (arXiv:1610.09656) | [`caps/pg3_q71_k272.txt`](caps/pg3_q71_k272.txt) |

### Theorem (New Upper Bounds on $t_2(4, q)$ and $t_2(3, q)$)

Explicit coordinate sets in [`caps/`](caps/) establish:

$$t_2(4, 17) \le 251, \qquad t_2(4, 19) \le 303, \qquad t_2(4, 23) \le 417, \qquad t_2(3, 61) \le 228, \qquad t_2(3, 71) \le 272.$$

Each bound is constructive and verified exhaustively over the entire projective space $\mathrm{PG}(N, q)$.

## Coding-Theoretic Corollaries (Quasi-Perfect Linear Codes with $d = 4$, $r = 2$)

Viewing the $n$ normalized projective representatives of a complete $n$-cap $K \subset \mathrm{PG}(N, q)$ as the columns of an $(N+1) \times n$ parity-check matrix $H$ over $\mathbb{F}_q$:

1. **Full redundancy:** Completeness implies $\langle K \rangle = \mathrm{PG}(N, q)$, so $\operatorname{rank}_{\mathbb{F}_q}(H) = N + 1$ and $\mathcal{C} = \ker(H)$ is a $q$-ary linear $[n, n - N - 1, d]_q$ code.
2. **Minimum distance $d(\mathcal{C}) = 4$:** No three columns of $H$ are linearly dependent ($d \ge 4$), and every witness contains an explicit pair of intersecting secant lines yielding a weight-4 codeword in $\ker(H)$ ($d = 4$).
3. **Covering radius $r(\mathcal{C}) = 2$ (quasi-perfect):** Every nonzero syndrome in $\mathbb{F}_q^{N+1}$ is either a scalar multiple of a column of $H$ (weight 1) or a linear combination of two columns of $H$ (weight 2), matching the sphere-packing lower bound $r(\mathcal{C}) = \lfloor (d-1)/2 \rfloor + 1 = 2$.
4. **Reduced covering density $\mu(\mathcal{C})$:** Following Cohen, Lobstein, and Sloane (*IEEE Trans. Inform. Theory* **32**, 1986), the covering density is

$$\mu(\mathcal{C}) = \frac{1}{q^{N+1}} \sum_{i=0}^{2} (q-1)^i \binom{n}{i} = \frac{1 + n(q-1) + \binom{n}{2}(q-1)^2}{q^{N+1}}.$$

All five complete caps reduce the covering density $\mu(\mathcal{C})$ relative to the corresponding prior record codes:

| Space | Linear Code $[n, k, d]_q$ | Covering Radius $r$ | Prior $\mu(\mathcal{C})$ | **New $\mu(\mathcal{C})$** | Min Secant Mult. | Max Secant Mult. | Mean Secant Mult. |
|---|---|---:|---:|---:|---:|---:|---:|
| `PG(4, 17)` | `[251, 246, 4]_17` | `2` | `5.796077` | **`5.659737`** | `1` | `17` | `5.673` |
| `PG(4, 19)` | `[303, 298, 4]_19` | `2` | `6.228922` | **`5.989028`** | `1` | `19` | `6.000` |
| `PG(4, 23)` | `[417, 412, 4]_23` | `2` | `6.776791` | **`6.523798`** | `1` | `20` | `6.532` |
| `PG(3, 61)` | `[228, 224, 4]_61` | `2` | `6.788706` | **`6.729420`** | `1` | `20` | `6.735` |
| `PG(3, 71)` | `[272, 268, 4]_71` | `2` | `7.159948` | **`7.107497`** | `1` | `21` | `7.112` |

## Witness Format

Each file in [`caps/`](caps/) stores one canonical projective representative per line as $N+1$ space-separated integers in $\{0, 1, \dots, q-1\}$, normalized so that the first nonzero coordinate equals $1$, sorted in lexicographic order. Metadata, exact algebraic invariants, and SHA-256 digests are indexed in [`caps/index.json`](caps/index.json).

## Independent Verification

Run the standalone zero-dependency Python 3 verifier:

```bash
sha256sum -c SHA256SUMS
python3 verify_caps.py
```

For every witness in `caps/index.json`, `verify_caps.py` independently checks:
- File SHA-256 integrity, cardinality $n$, and canonical projective normalization over $\mathbb{F}_q$.
- Full projective span $\operatorname{rank}_{\mathbb{F}_q}(H) = N + 1$ by exact Gaussian elimination over $\mathbb{F}_q$.
- Exact cap property (no 3 collinear points) by enumerating all $\binom{n}{2}(q-1)$ non-endpoint points on all secant lines of $K$.
- Exact completeness over all $|\mathrm{PG}(N, q)| - n$ external points and exact secant-multiplicity / covering-density invariants.
- Exact minimum distance $d = 4$ via an explicit weight-4 codeword in $\ker(H)$.
- Two fail-closed mutation controls: deleting the last point must violate completeness, and substituting a collinear point on a secant must violate the cap property.

## References

1. D. Bartoli, A. A. Davydov, A. A. Kreshchuk, S. Marcugini, F. Pambianco, *"Tables, bounds and graphics of the smallest known sizes of complete caps in the spaces $\mathrm{PG}(3,q)$ and $\mathrm{PG}(4,q)$"*, `arXiv:1610.09656` [math.CO] (2016); companion journal article *"Upper bounds on the smallest size of a complete cap in the spaces $\mathrm{PG}(3,q)$ and $\mathrm{PG}(4,q)$"*, *Ars Combinatoria* **147** (2019), 87–96.
2. A. A. Davydov, G. Faina, S. Marcugini, F. Pambianco, *"On sizes of complete caps in projective spaces $\mathrm{PG}(n,q)$ and arcs in planes $\mathrm{PG}(2,q)$"*, *Journal of Geometry* **94** (2009), 31–58.
3. G. Faina, F. Pasticci, L. Schmidt, *"Small complete caps in Galois spaces"*, *Ars Combinatoria* **105** (2012), 299–303.
4. I. Platoni, *"Complete caps in $\mathrm{AG}(3,q)$ from elliptic curves"*, *Journal of Algebra and Its Applications* **13** (2014), 1450050.
5. G. D. Cohen, M. G. Karpovsky, H. F. Mattson Jr., J. R. Schatz, *"Covering radius — survey and recent results"*, *IEEE Transactions on Information Theory* **31** (1985), 328–343.
6. G. D. Cohen, A. C. Lobstein, N. J. A. Sloane, *"Further results on the covering radius of codes"*, *IEEE Transactions on Information Theory* **32** (1986), 680–694.
