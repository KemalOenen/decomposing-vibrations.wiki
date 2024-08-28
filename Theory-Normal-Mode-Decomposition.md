# Decomposition of normal modes

## The B-matrix

Given a molecule with $N$ atoms, there are $3N$ Cartesian coordinates or $\vec{X}$ or $S = 3N-6(5)$ internal coordinates $\vec{X}$.

+ $\vec{X}^T = (x_1,x_2,z_1 ... x_N,y_N,z_N)$
+ $\vec{R}^T = (r_1,r_2 ... r_S)$

Using the Wilson B-Matrix, the coordinate systems can be transformed into each other.

$\vec{R} = B \cdot \vec{X}$

# Force constant matrixes

The potential energy of a given molecule can be approximated by the quadratic force constants, which are second derivatives of the energy E with respect to Cartesian or internal coordinates:

+ $f_{ij} = \frac{\partial^2 E}{\partial x_i \partial x_k}$
+ $F_{ij} = \frac{\partial^2 E}{\partial r_i \partial r_j}$

Now using the Wilson B-Matrix we defined bevore the matrices can be transformed into each other [(Matrix-Transformation](https://de.wikipedia.org/wiki/Basiswechsel_(Vektorraum))

+ $F = (\tilde{B}^{-1})^T f \tilde{B}^{-1}$
+ $f = \tilde{B}^T F \tilde{B}$
