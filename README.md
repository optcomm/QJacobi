These files accompany the manuscript

"Let the Qudit Do the Jacobi: A Structured Quantum Algorithm for Spectral Decomposition"

by A. Mandilara.

The files Convergence_Fig2_github.nb and Sweeps_Fig3_github.nb simulate the proposed Jacobi Qudit Algorithm (JQA), while GenericJacobi_Sweeps_Fig3_github.nb implements the classical generic Jacobi algorithm for the diagonalization of unitary matrices. The essential difference between the two approaches lies in the parametrization of the elementary Givens rotations. JQA employs a product of two sequential single-parameter rotations, whereas the classical generic Jacobi algorithm uses a single two-parameter Givens rotation.

Convergence_Fig2_github.nb

This program investigates the convergence behavior of JQA. The user specifies the dimension d of the unitary matrix, and the program monitors the evolution of the global off-diagonal cost function throughout the diagonalization process.

To obtain statistically meaningful results, the program averages over an ensemble of LL Haar-random unitary matrices. At the end of the simulation, a figure analogous to Fig. 2 of the manuscript is generated.

Sweeps_Fig3_github.nb and GenericJacobi_Sweeps_Fig3_github.nb

These programs investigate the scaling of the number of Jacobi sweeps with the matrix dimension. Since a complete Jacobi sweep consists of d(d−1)/2 pivot operations, an approximately constant number of sweeps implies the observed empirical O(d
^2
) scaling in the total number of pivot operations.

For a prescribed target accuracy, the programs generate ensembles of LL Haar-random unitary matrices and record the number of pivot operations (and corresponding sweeps) required for convergence. Simulations are performed for matrix dimensions

d=5,10,15,20,25,30,

allowing the user to reproduce results similar to Fig. 3 of the manuscript.

Generation of Haar-random unitary matrices

The numerical experiments employ random unitary matrices distributed according to the Haar measure. The implementation follows the standard QR-decomposition approach, in which a complex Ginibre matrix is generated, orthonormalized via QR decomposition, and subsequently phase-corrected to ensure uniform sampling over the unitary group.

The code is intended for reproducibility of the numerical results presented in the manuscript and is provided as a reference implementation rather than an optimized software package.
