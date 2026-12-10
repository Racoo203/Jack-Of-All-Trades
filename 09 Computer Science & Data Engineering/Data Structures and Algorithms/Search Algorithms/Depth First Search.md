Input: Graph $G$, Initial vertex $A$.
Output: Dictionary with the distances from $A$ and dictionary with the precedents.

Step 1: Assign a distance $0$ to the origin $A$ and mark the rest of the vertices with distance $\infty$. Assign the predecessor of all vertices as `NULL`. Add $A$ to the visited list $z$.

```
L = {
	"A": ["B", "C"],
	"B": ["A", "D", "E"],
	"C": ["A", "F"],
	"D": ["B"],
	"E": ["B", "F"],
	"F": ["C", "E"]
}
```
So the distance dictionary and predecessor dictionary look as follows:
```
dist = {
	"A": 0,
	"B": ∞,
	"C": ∞,
	"D": ∞,
	"E": ∞,
	"F": ∞
}
```

```
pred = {
	"A": NULL,
	"B": NULL,
	"C": NULL,
	"D": NULL,
	"E": NULL,
	"F": NULL
}
```
Step 2: For all neighbors $w$ of vertex $v$ in which we currently stand, if $w$ hasn't been visited yet:
- Assign `dist[w] = dist[v] + 1`
- Assign `pred[w] = v`
Continue exploring from $w$

Step 3: When $v$ doesn't have any neighbors to visit, return to the predecessor and continue with the next neighbor that hasn't been visited from this predecessor.

Step 4: Return the dictionary of the distances and predecessors.

With $v = A$:
```
dist = {
	"A": 0,
	"B": 1,
	"C": ∞,
	"D": ∞,
	"E": ∞,
	"F": ∞
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": NULL,
	"D": NULL,
	"E": NULL,
	"F": NULL
}
```
With $v = w = B$:
```
dist = {
	"A": 0, # Already visited, skipped
	"B": 1,
	"C": ∞,
	"D": 2, # New w
	"E": ∞,
	"F": ∞
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": NULL,
	"D": "B",
	"E": NULL,
	"F": NULL
}
```
With $v = w = D$:
```
dist = {
	"A": 0,
	"B": 1,
	"C": ∞,
	"D": 2, # Already visited, skipped
	"E": ∞,
	"F": ∞
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": NULL,
	"D": "B",
	"E": NULL,
	"F": NULL
}
```
All neighbors visited, so we return $v = B$
```
dist = {
	"A": 0,
	"B": 1,
	"C": ∞,
	"D": 2, # Already visited, skipped
	"E": 2, # New w
	"F": ∞
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": NULL,
	"D": "B",
	"E": "B",
	"F": NULL
}
```
With $v = w = E$:
```
dist = {
	"A": 0,
	"B": 1, # Already visited, skipped
	"C": ∞,
	"D": 2,
	"E": 2,
	"F": 3, # New w
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": NULL,
	"D": "B",
	"E": "B",
	"F": "E"
}
```
With $v = w = F$:
```
dist = {
	"A": 0,
	"B": 1,
	"C": 4, # New w
	"D": 2,
	"E": 2,
	"F": 3,
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": "F",
	"D": "B",
	"E": "B",
	"F": "E"
}
```

## See also
[[Graph (Topology)]], [[Irreducible Class]]
