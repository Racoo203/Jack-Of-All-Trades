Input: Weighted Graph $G$, Initial vertex $A$.
Output: Dictionary with the distances from $A$ and dictionary with the precedents.

Step 1: Assign a distance $0$ to the origin $A$ and mark the rest of the vertices with distance $\infty$. Assign the predecessor of all vertices as `NULL`. Add $A$ to the visited list $z$.

```
L = {
	"A": [("B", 6), ("C", 2), ("D", 1)],
	"B": [("A", 6), ("D", 4)],
	"C": [("A", 2), ("D", 8)],
	"D": [("A", 1), ("B", 4), ("C", 8), ("E", 2)],
	"E": [("D", 2)]
}
```
So the distance dictionary and predecessor dictionary look as follows:
```
dist = {
	"A": 0,
	"B": ∞,
	"C": ∞,
	"D": ∞,
	"E": ∞
}
```

```
pred = {
	"A": NULL,
	"B": NULL,
	"C": NULL,
	"D": NULL,
	"E": NULL
}
```
Step 2: For all vertices that haven't been marked as complete, select the one with the smallest distance and mark as complete.

Step 3: Starting from the vertex just marked as complete, calculate the total distance to each neighbor. If this distance is smaller than the one previously calculated, modify the distance and predecessor.

Step 4: Repeat until marking all vertices as complete.
$$\text{marked} = [A]$$
With $v = A$,
```
dist = {
	"A": 0,
	"B": 6,
	"C": 2,
	"D": 1,
	"E": ∞
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": "A",
	"D": "A",
	"E": NULL
}
```
Then we have $$\text{marked} = [A, D]$$Then $v = D$,
```
dist = {
	"A": 0,
	"B": 5,
	"C": 2,
	"D": 1,
	"E": 3
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": "A",
	"D": "B",
	"E": "D"
}
```
Then we have $$\text{marked} = [A, D, C]$$Then $v = C$. We note the total distance can't be smaller than any of the ones we already have, and so one marks all the vertices and the algorithm is done. 

## See also
[[Dynamic programming]], [[Graph (Topology)]]
