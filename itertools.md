```
from itertools import product, permutations, combinations, combinations_with_replacement

colors = [1, 2]
sizes = [3, 4, 5]

results = product(colors, sizes)

print(list(results))
print("perm", list(permutations(sizes)))
print("comb", list(combinations(sizes, 2)))
print("comi", list(combinations_with_replacement(sizes,2)))
```
