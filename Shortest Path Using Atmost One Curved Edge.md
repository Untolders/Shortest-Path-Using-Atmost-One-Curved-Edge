Given an undirected, connected graph with V vertices numbered from 0 to V-1 and E double-edges, represented as a 2D array edges[][]. Each double-edge is represented by a tuple (x, y, w1, w2), which indicates that there are two edges between vertices x and y: a straight edge with weight w1 and a curved edge with weight w2.

You are given two vertices a and b and you have to go from a to b through a series of edges such that in the entire path, you can use at most 1 curved edge. Your task is to find the shortest path from a to b satisfying the above condition.
If no such path exists that satisfies this restriction, return -1.

Note: It is guaranteed that the shortest path value will fit in a 32-bit integer.

Examples:
```
Input: V = 4, E = 4, a = 1, b = 3, edges[][] = [[0, 1, 1, 4], [0, 2, 2, 4], [0, 3, 3, 1], [1, 3, 6, 5]]

Output: 2
Explanation:
We can follow the path 1 -> 0 -> 3, this gives a distance of 1+3 = 4 if we follow all straight paths. But we can take the curved path  from 0 -> 3, which costs 1. This will result in a cost of 1 + 1 = 2.
```
```
Input: V = 2, E = 1, a = 0, b = 1, edges[][] = [[0, 1, 4, 1]]

Output: 1
Explanation:
Take the curved path from 0 to 1 which costs 1. 
```
Constraints:
1 ≤ V ≤ 106
0 ≤ E ≤ 106

0 ≤ a, b ≤ V - 1
0 ≤ edges[i][0], edges[i][1] ≤ V-1
0 ≤ edges[i][2], edges[i][3] ≤ 104

```cpp
class Solution {
  public:
    int shortestPath(int V, int a, int b, vector<vector<int>> &edges) {
     int E = edges.size();
        vector<vector<vector<int>>> adj(V);
        for(int i = 0; i < E; i++) {
            adj[edges[i][0]].push_back({edges[i][1], edges[i][2], edges[i][3]});
            adj[edges[i][1]].push_back({edges[i][0], edges[i][2], edges[i][3]});
        } 
        vector<vector<int>> dist(V, vector<int>(2, INT_MAX));
        priority_queue<vector<int>, vector<vector<int>>, greater<vector<int>>> pq;
        pq.push({0, 0, a}); pq.push({0, 1, a});
        dist[a][0] = 0; dist[a][1] = 0;
        while(!pq.empty()) {
            auto it1 = pq.top();
            pq.pop();
            int d = it1[0], i = it1[1], n = it1[2];
            if(d > dist[n][i]) continue;
            dist[n][i] = d;
            for(auto it2 : adj[n]) {
                int nbr = it2[0], d1 = it2[1], d2 = it2[2];
                if(dist[nbr][i] > d + d1) {
                    pq.push({d + d1, i, nbr});
                    dist[nbr][i] = d + d1;
                }
                if(i == 1) continue;
                if(dist[nbr][1] > d + d2) {
                    pq.push({d + d2, 1, nbr});
                    dist[nbr][1] = d + d2;
                }
            }
        }
        int ans = min(dist[b][0], dist[b][1]);
        if(ans == INT_MAX) ans = -1;
        return ans;
    }
};
```
