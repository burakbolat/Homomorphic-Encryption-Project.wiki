Welcome to the Homomorphic-Encryption-Project wiki!

The project implements ["Counting the number of non-reachable nodes"](https://www.geeksforgeeks.org/count-number-non-reachable-nodes/) with [Homomorphic Encryption](https://github.com/microsoft/SEAL#homomorphic-encryption).  
[Microsoft EVA](https://github.com/Microsoft/EVA) Python compiler tool and [Microsoft SEAL](https://github.com/microsoft/SEAL) library are used for Homomorphic Encryption.

### Problem
We are given a set of vertices and edges. The aim is counting non-reachable nodes from the head node. In this project, graphs have size ranging from 32 nodes to 64 nodes. Graphs are created randomly connected. Creation of a graph handeled via [networkx Python package](https://networkx.org/). There exist a few random graph generator. The following used in this project.
```
(G = nx.erdos_renyi_graph(n, p))
inputs: 
- n: number of nodes
- p: possibility of having edge between any two nodes
output:
- G: networkx graph
```
### Classical Solutions  
Both graph search methods, namely Depth First Search (DFS) and Breadth First Search (BFS), may be used, since walking order does not impact the end result. As usual, one can mark visited nodes while walking on graph starting from the head node. After search completed, visited and non-visited nodes are easily counted.  

One other solution that I thought depends on matrix multiplication of adjacency matrix (A). It basically follows the intuition that the multiplication of A and transpose of A is adjacency matrix of length of 2 paths (A^2). If I find adjacency matrix of paths of length 1 to n-1, each row i can be read as connectivity list of ith node.
```
Psuedo code for A^(1..n-1)

A <- Adjacency Matrix
A^0 <- A
for i in range(n-1):
  A^i <- A^i + Identity(n)  # Add Identity at each step to have paths of length from 1 to n, intead of just n
  A^i+1 <- A^i x A.T

return A^n-1
```

Note: DFS is used for ground truth calculation.

### Homomorphic Solution Trial-1 (Matrix Multiplitcation)
I tried to implement two methods. First, I tried to get A^n-1 by implementing matrix multiplication. In this project, matrices have special forms like A^T = A and A is symmetric matrix. Therefore, A^i+1 x A.T = A^i+1 x A. Also, computing upper or lower triangle is enough since resulting adjacency matrix (A^i+1) is also symmetric. In the code, attempts can be seen as commented. That did not worked since it exceeds bit modulus for given parameters.  

For insterested persons, I followed [the issues under SEAL repository](https://github.com/microsoft/SEAL/issues?q=is%3Aissue). Two of them seemed promising [issue 1](https://github.com/microsoft/SEAL/issues/451) [issue 2](https://github.com/microsoft/SEAL/issues/436) (Note: at the end of the day, they point the same presentation). However, the proposed methods are efficient for plain text matrix and cipher text vector multiplication, where I try to  cipher-cipher matrices multiplication. As long as I read, there are studies for this operation, but, it exceeds my knowledge since SEAL requires deeper expertise for lower details.

### Homomorphic Solution Trial-2 (BFS-like)
In this solution, I get first rows elements and create masks for them. Psuedo code:
```
y = [1, 0..0]
graph << shifted such that the column for which mask is creating for is the first element.
y << y*graph
As a result, 
  if graph[0][column] == 1, y = [1, 0..0]
  other wise y = [0, 0..0]
```
Then, as the next step, y is became to length of n. That is, if graph[0][column] == 1, resulting mask = [non-zero .. non-zero, 0..0] where number of non-zeros are number of nodes n. Other wise if corresponding column element is 0, mask is all 0s.   
Putting in this way, we have mask of non-zeros for rows (or nodes) where head node has connection with it. I added all masks after shifting them to appropriate positions. Having all maskes added, I multiply masks with graph and sum all results on the first row. That gives us, connections of the head node (from initial input) and connections of its connections (from masking and adding on the first row).  
After that, as in the matrix case, iterating for n-1 times gives the results of all connections with head node. However, the algorithm can not compile because of bit modulus error even relinearization using functions.  
Here, I have to open brackets. In C version of SEAL, it allows relinearization directly in code. I could not find any wrapping function for Python [The source of wrapping functions](https://github.com/microsoft/EVA/blob/main/python/eva/wrapper.cpp). Also, I could not find a issue, however, I feel that calling functions in EVA program relinearizes its outputs in the return of the function. The reason of such issues may be caused from the line in simulate function:
```
config['lazy_relinearize'] = 'true'
```
Consequently, multiplications increases scales significantly and I could not find a solution without multiplication (spending a day on negate, shift and add to implement masking without multiplication). Therefore, I divided implementation into functions. Moreover, for each iteration where we find a one step further connections, I return the graph to client. Client compares it with previous graph to see if the head node's row has changed (i.e. we explored new connections from head node's previous connections). If there is no new paths, program halts, otherwise, graph is resent to server to explore one step further connections. Instead of comparison, we can let program to run n-1 times (which is also the worst case with comparision).  
The other reason why at every step the result is sent back is the overflow problem. Since masks are not perfectly ones and zeros and multiple connections to one node is possible. Connectivity list includes numbers that are rapidly exploding. If client does not normalize them into 1s and 0s, server program has the problem of variance. Please see [the issue](https://github.com/microsoft/SEAL/issues/260).
 