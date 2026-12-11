## worldvolume

The **worldvolume** programme applies discrete differential geometry to biological
cell-state graphs. Its two libraries split the work between measurement and
certified arithmetic.

**plaquette** decomposes staged transport flows on $k$-nearest neighbour cell
graphs into gradient, curl and harmonic parts by the combinatorial Hodge theorem,
then measures Ollivier--Ricci curvature, Bakry--\'Emery curvature, Raychaudhuri
focusing and Wilson loop holonomy on the same complex.

**certnum** supplies the numerical primitives that plaquette and its CUDA back-end
share: interval arithmetic, compensated sums and rounding-mode control, each with
Lean-proved error bounds.
