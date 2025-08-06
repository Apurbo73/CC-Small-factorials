# CC Small factorials


```python
import math

# Read number of test cases
t = int(input())

# Process each test case
for _ in range(t):
    n = int(input())
    print(math.factorial(n))
```

### Explanation:

* `math.factorial(n)` is used to compute the factorial of `n`.
* The program first reads the number of test cases `t`.
* Then it reads `t` integers and prints the factorial of each one on a new line.

### Example Usage:

**Input:**

```
4
1
2
5
3
```

**Output:**

```
1
2
120
6
```

This code handles values up to `100!` without overflow because Python supports arbitrarily large integers.

