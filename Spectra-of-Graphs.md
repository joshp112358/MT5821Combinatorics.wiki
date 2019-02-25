A _simple graph_ Γ is an undirected graph with no loops or repeated edges. 

The _adjacency matrix_ of simple graph Γ is the 0-1 matrix A indexed by the vertex set V(Γ), where A_xy = 1 when there is an edge from x to y in V(Γ) and A_xy = 0 otherwise.

The _degree matrix_ D of A is a diagonal matrix with D_ii = degree of vertex i, and 0 otherwise. 

The _Laplacian matrix_ of Γ is L = D - A, where D is the degree matrix of A. 

The _signless Laplacian matrix_ of Γ is Q = D + A. 

A property of Laplacian and signless Laplacian matrices are that they are _positive semi definite_, that is they are symmetric with non-negative eigenvalues. Specifically, M is positive semi definite if v^TMv ≥ 0 for all v ∈ V.

The _spectrum_ of a matrix is the set of its eigenvalues with its multiplicities. 

The _Laplace spectrum_ of a graph is the spectrum of its Laplacian matrix. 

The _characteristic polynomial_ of A is the polynomial pA(θ) = det(θI − A)

## Spectrum of graphs and matrices

The _nxn all-1 matrix_ J has rank 1, with eigenvector j =  [1,1,...,1] with eigenvalue n. The spectrum of J is n
^1 and 0^n−1, (i.e. eigenvalue n has multiplicity 1 and 0 has multiplicity n-1)

## References
https://homepages.cwi.nl/~aeb/math/ipm/ipm.pdf
