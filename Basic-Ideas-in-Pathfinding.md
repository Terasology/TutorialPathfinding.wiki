# Basic Ideas in Pathfinding
## Dijkstra's algorithm
Dijkstra's is a very well known pathfinding algorithm that finds the shortest paths between nodes by traversing the nodes in the order of least distances. 
### Explanation
We first assign the distance to all nodes as infinity except the one we start at, which is assigned a 0. At each step, we move to the neigbouring node which has the least distance assigned to it. We then assign the distances to all the adjacent nodes based on the distance to the current node, added to the edge weight, ie, the distance between the nodes. We only assign distances to a node if it is lesser than the distance we had already achieved.
A remarkable property of this algorithm is that, whenever we 'move' to a node, it's distance is fixed, and that is the shortest distance.

### Implementation

`for (int i = 1; i <= n; i++) distance[i] = INF;`

`distance[x] = 0;`
`q.push({0,x});`
`while (!q.empty()) {`
`int a = q.top().second; q.pop();`
`if (processed[a]) continue;`
`processed[a] = true;`
`for (auto u : adj[a]) {`
`int b = u.first, w = u.second;`
`if (distance[a]+w < distance[b]) {`
`distance[b] = distance[a]+w;`
`q.push({-distance[b],b});`
`}`

Generally, a priority queue (denoted by q) is used that always has the maximum valued node at the top. Since we want minimum, we use the negative values instead of modifying the data-structure.

## A-star algorithm  
