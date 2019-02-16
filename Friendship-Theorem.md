# Theorem 1: The Friendship Theorem (Erdös, Rényi, Sós) 

Suppose that G is a finite graph in which any two vertices have precisely one common neighbor. Then there is a vertex which is adjacent to all other vertices.

![](https://i.ibb.co/yVScmCM/Untitled-drawing.png)

## Step 1: Show that G is either regular or a windmill graph. 

Let G be a friendship graph, a finite graph in which any two vertices have precisely one common neighbor.

### Claim 1.1: ![f1] is not a subgraph of G and the maximum distance between two vertices is 2. 
Proof: Note, in the graph ![f1], between two non-adjacent vertices, they have 2 common neighbors, which contradicts the hypothesis of the theorem. Moreover, between 2 non-adjacent vertices v and w, they have one common neighbor u, and hence the maximum path is of length 2, (uvw forms a path of length 2).

### Claim 1.2: Any 2 non-adjacent vertices have the same degree
Proof: Let u be a vertex in G and have k neighbors, ![f2]. 

![](https://i.ibb.co/JHW213n/final-friendship-graph.png)

## References
https://math.mit.edu/~apost/courses/18.204-2016/18.204_Elizabeth_Walker_final_paper.pdf

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=C_4
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=w_1,w_2,...,w_k
