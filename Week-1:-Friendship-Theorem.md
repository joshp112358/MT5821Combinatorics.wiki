# The Friendship Theorem (Erdös, Rényi, Sós) 

Suppose that G is a finite graph in which any two vertices have precisely one common neighbor. Then there is a vertex which is adjacent to all other vertices.

![](https://i.ibb.co/2NHFjWg/Screen-Shot-2019-02-16-at-1-33-27-AM.png)

![](https://i.ibb.co/yVScmCM/Untitled-drawing.png)

## Step 1: Show that G is either regular or a windmill graph. 

Let G be a friendship graph, a finite graph in which any two vertices have exactly one common neighbor.

### Claim 1.1 (![c4] condition and Path-2 condition): ![c4] is not a subgraph of G and the maximum distance between two vertices is 2. 
Proof: Note, in the graph ![c4], two non-adjacent vertices have 2 common neighbors, which contradicts the hypothesis of the theorem. Moreover, between 2 non-adjacent vertices u and w, they have one common neighbor v, and hence the maximum path is of length 2, (uvw forms a path of length 2).

### Claim 1.2: Any 2 non-adjacent vertices have the same degree.
Proof:
Let u be a vertex in G and have k neighbors, ![w1k]. If v, a vertex in G, is not adjacent to u, then v is adjacent to one of ![w1k], say ![w2]. Moreover, to satisfy the friendship conditions, there exists vertex in ![w1k], say ![w1], that is adjacent to ![w2]. Likewise there exists vertex ![x] adjacent to v and x. By the Path-2 condition, there must exist vertices ![mi] between ![w3k] and v, and none of these ![mi] are adjacent to ![w1x], by the ![C4] condition. Note, no extra edges exist between ![mi] and ![w3k], by the ![C4] condition, so there are precisely k-2 such ![mi]s. This implies deg(u) <= deg(v), and by symmetry, deg(v) <= deg(u), which implies deg(u) = deg(v).

![](https://i.ibb.co/JHW213n/final-friendship-graph.png)

### Claim 1.3: G is either regular or a windmill graph.
Proof:
G is either regular or not regular. In step 2, the regular case will be considered. 
If it is not regular, consider vertices a and b, which have different valencies. By the contrapositive of Claim 1.2, a and b are necessarily connected, and by the Friendship condition, there exists one vertex c that is connected to both of them, where deg(c) =! deg(a) =! deg(b). Any further vertex x is joined to precisely one of a or b, but not both, by the C4 Condition. If x is adjacent to a then all other vertices are adjacent to a, as per the image below. Hence if G is not regular, it is a friendship graph
![](https://i.ibb.co/0rTH5LM/Untitled-drawing-1.png)

## Step 2: Show that the only regular graph satisfying the friendship condition is a triangle, which is not a counterexample. In other words, show that G has valency k = 2. 

Let G be a finite graph in which any two vertices have precisely one common neighbor, and let G be k-regular. 
Let A be the adjacency matrix of G, let I be the identity matrix, and let J be the all-1 matrix.

I will note and prove a few standard facts about A.

   1.  A is a real symmetric matrix with 0s on the diagonal and 0's and 1's every else. Because of regularity, its 
       rows and columns sum to k. 
   2.  Let V(G) = ![vik]. Then the sum of the ith column, (or ith row) is precisely the valency of ![vi]. 
   3.  k is an eigenvalue of A with eigenvector ![All1] This is equivalent to saying Av = kv. Note ![Av].
   4. The ij-th entry of ![A2] is the number of paths of length 2 between vertices ![vi] and ![vj].
   5. Let A be a n×n real symmetric matrix. Then there is an orthogonal matrix P such that P−1AP is diagonal. 
      Equivalently, there is an orthonormal basis for Rn consisting of eigenvectors of A.

![](https://i.ibb.co/h7YMmTZ/Untitled-drawing-2.png)
### Claim 2.1: ![A2] = kI + (J - I) 
![](https://i.ibb.co/vqDTZnL/Untitled-drawing-4.png)
Proof: 
If ![idnej], by the Path-2 condition, there exists a path of distance 2 between any 2 vertices, and hence the ijth entry of ![A2] is 1. 
If i = j, then the ijth entry is ![ai] inner product ![a_i], where ![ai] is the ith column (or row) of A, and hence this is precisely the valency of G, k. 
To create the equation, one takes kI, add J, and eliminate over counting by subtracting I. 
### Claim 2.2: The eigenvalues of ![A2] are n + k - 1 = k^2 and k-1 which implies the eigenvalues of A are k and ![sqrtk-1].
Proof:
Let x be an eigenvector of ![A2]. By (3) A has eigenvalue k and hence ![A2] has eigenvalue k^2 with eigenvector j.  
If x != j, then x is orthogonal to j, which means x inner product j = 0, which means sum of x_i is 0. 
so ![A2] x = ((k−1)I+J)x = (k−1)x + Jx = (k-1)x. 

Hence A has eigenvalues k (with multiplicity 1) and +√k−1 (with multiplicity r) and -√k−1 (with multiplicity s) where r+s=n-1.

### Claim 2.3: k = 2
The trace of A = 0, and should equal the sum of its eigenvalues, hence, k + r√k−1 − s√k−1 = 0. 
So (r − s)^2(k − 1)=k^2 Thus (k − 1) divides k^2, which is only true for k = 2. 

Conclusion, so G is a windmill graph.

## References

https://math.mit.edu/~apost/courses/18.204-2016/18.204_Elizabeth_Walker_final_paper.pdf

[C4]: http://chart.apis.google.com/chart?cht=tx&chl=C_4
[w1k]: http://chart.apis.google.com/chart?cht=tx&chl=w_1,w_2,...,w_k
[w1]: http://chart.apis.google.com/chart?cht=tx&chl=w_1
[w2]: http://chart.apis.google.com/chart?cht=tx&chl=w_2
[w3k]: http://chart.apis.google.com/chart?cht=tx&chl=w_3,...,w_k
[mi]: http://chart.apis.google.com/chart?cht=tx&chl=m_i
[w1x]: http://chart.apis.google.com/chart?cht=tx&chl=w_1,w_2,x,
[x]: http://chart.apis.google.com/chart?cht=tx&chl=x
[vik]: http://chart.apis.google.com/chart?cht=tx&chl=[v_1,v_2,...,v_k]
[vi]: http://chart.apis.google.com/chart?cht=tx&chl=v_i
[vj]: http://chart.apis.google.com/chart?cht=tx&chl=v_j
[All1]: http://chart.apis.google.com/chart?cht=tx&chl=v=(1,...,1)^T
[Av]: http://chart.apis.google.com/chart?cht=tx&chl=Av=[k,...,k]^T=kv
[A2]: http://chart.apis.google.com/chart?cht=tx&chl=A^2
[A2=]: http://chart.apis.google.com/chart?cht=tx&chl=A^2
[sqrtk-1]: http://chart.apis.google.com/chart?cht=tx&chl=\sqrt(k-1)
[ai]: http://chart.apis.google.com/chart?cht=tx&chl=a_i
[aj]: http://chart.apis.google.com/chart?cht=tx&chl=a_j
[idnej]: http://chart.apis.google.com/chart?cht=tx&chl=i\neq\j
[