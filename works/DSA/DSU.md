### DSU - Disjoint Set Union (Union-Find)

Disjoint Set Union (DSU), also known as Union-Find, is a data structure that keeps track of a set of elements partitioned into disjoint (non-overlapping) subsets. It supports two main operations efficiently:

1. **Find**: Determine which subset a particular element is in. This can be used for checking if two elements are in the same subset.
2. **Union**: Join two subsets into a single subset.

DSU is commonly used in algorithms that deal with connected components, such as Kruskal's algorithm for finding the Minimum Spanning Tree (MST).

- **Time Complexity**:
  - Find: O(α(n)) amortized, where α is the inverse Ackermann function.
  - Union: O(α(n)) amortized.
- **Space Complexity**: O(n), where n is the number of elements, for storing parent and rank arrays.
- **Video**: [DSU - Disjoint Set Union (Union-Find)](https://www.youtube.com/watch?v=aBxjDBC4M1U&t=2414s)

DSU can be implemented with path compression and union by rank or union by size to achieve nearly constant time operations.

- **Path Compression**: During the Find operation, make each node on the path point directly to the root, flattening the structure and speeding up future operations.
- **Union by Rank**: Always attach the smaller tree under the root of the larger tree to keep the overall tree shallow.
- **Union By Size**: Always attach the smaller tree under the root of the larger tree based on the size of the trees to keep the overall tree shallow.

**General Idea**
1. Initialize each element to be its own parent and set the rank of each element to 0.
2. To find the representative of a set containing element x, follow the parent pointers until reaching the root. Apply path compression by making each node on the path point directly to the root.
3. To union two sets containing elements x and y, first find their roots. Attach the smaller tree under the root of the larger tree based on rank. If ranks are equal, choose one root as the new root and increment its rank by 1.
4. Repeat the above steps for all union and find operations as needed.
5. **Sample Problem**: [Number of Operations to Make Network Connected](https://leetcode.com/problems/number-of-operations-to-make-network-connected/)


**Problem Agnostic Solution:**
```python
class Solution:
    def DSU(self, n):
        self.n = n
        self.parent = [i for i in range(n)]
        self.rank = [0] * n
        self.size = [1] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union_by_rank(self, x, y):
        root_x = self.find(x)
        root_y = self.find(y)
        if root_x == root_y:
            return
        if self.rank[root_x] < self.rank[root_y]:
            self.parent[root_x] = root_y
        elif self.rank[root_x] > self.rank[root_y]:
            self.parent[root_y] = root_x
        else:
            self.parent[root_y] = root_x
            self.rank[root_x] += 1

    def union_by_size(self, x, y):
        root_x = self.find(x)
        root_y = self.find(y)
        if root_x == root_y:
            return
        if self.size[root_x] < self.size[root_y]:
            self.parent[root_x] = root_y
            self.size[root_y] += self.size[root_x]
        else:
            self.parent[root_y] = root_x
            self.size[root_x] += self.size[root_y]

    def connected(self, x, y):
        return self.find(x) == self.find(y)

    def get_size(self, x):
        return self.size[self.find(x)]

    def get_parent(self, x):
        return self.find(x)

    def get_rank(self, x):
        return self.rank[self.find(x)]

    def get_all_parents(self):
        return [self.find(i) for i in range(self.n)]

    def get_all_sizes(self):
        return [self.size[self.find(i)] for i in range(self.n)]

    def get_all_ranks(self):
        return [self.rank[self.find(i)] for i in range(self.n)]

    def get_all_connected_components(self):
        components = {}
        for i in range(self.n):
            root = self.find(i)
            if root not in components:
                components[root] = []
            components[root].append(i)
        return list(components.values())

        
if __name__ == "__main__":
    n = 5
    dsu = DSU()
    dsu.DSU(n)
    dsu.union_by_rank(0, 1)
    dsu.union_by_size(2, 3)
    print(dsu.get_all_connected_components())
    print(dsu.get_all_parents())
    print(dsu.get_all_sizes())
    print(dsu.get_all_ranks())
    print(dsu.get_all_connected_components())
```

### Relevant Images:

![Construct Parent](image/DSU/construct-parent.png)

![Path Compression](image/DSU/path-compression.png)