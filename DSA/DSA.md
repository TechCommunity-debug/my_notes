# DSA (Data Structures and Algorithms)

- `Data structures` are ways to organize and store data efficiently, like arrays, stacks, queues, and trees in `main memory or RAM`.
- `Algorithms` are step-by-step methods used to solve problems efficiently.

<br/>

- To optimise and save `cpu cycles`, for less cost and better user experience.
- With optimization we can save `hardware cost`.

---

# Analysis of algorithms

- Execution speed of an algorithm/program depends on:
  1. Machine specifications (processing).
  2. Language.
     - C, C++ are compiled langauge i.e. `compiled code` (binary code) is your machine specific.
     - Java/python (slower) are interpreted language i.e. `intermediate code` is generated and it is run line by line by the interpritter.

# Asymptotic analysis

- The idea is to measure `order of growth of time` taken by a function or program `based on input size`.
- Does not depend upon machine, programming language.
- No need to implement, we can analyze algorithms.

## Asymptotic analysis steps:

1. Get expression of time taken by your code in terms of input size.
   - Write a actual time taken by a operation(math +,-,.. or comparison <,>,=,...) as C(constant).f
   - Write loops as n(input size).
2. Rules:
   - Multiple operations without loop will be consider as one operation.
   - Even if loop is runs less than or greater than times n, it will be consider as n.
   - Ignore lower order terms.
   - Ignore leading term constant.
     - In 2n + 9nlogn + 3 : ignore 3 & 2n & 9: so ans: nlogn.

```java
int sum(int n) {
    int sum = 0;
    for(int i=1; i<=n; i++) {
        for (int j=1; j<=i; j++) {
            sum = sum + 1;
        }
    }
    return sum;
}

// outer loop runs = n times.

// inner loop runs = it will run for i + (i+1) + (i+2) ... + (n-1) + (n).
// i.e. (n(n+1))/2. (sum of n first numbers).
// = (n(sq2) + n)/2


// C1*n²  → operation that grows like n².
// C2*n   → operation that grows like n.
// C3     → fixed work.

// Time taken: (C1 * n(sq2) + (C2 * n) + C3.


// For a very large n, the n² part becomes much bigger than n.
// So time complexity: O(n(sq2)).
```

# Order of growth

- Time growth of a algorith with input growth.

The asymptotic growth rates, from slowest to fastest, are:

$$
c
< \log\log n
< \log n
< n^{1/3}
< n^{1/2}
< n
< n^2
< n^3
< n^4
< 2^n
< n^n
$$

### Non-loop: `O(1)`

- **Example:** Add two numbers.

### Loop

- If the loop update function uses `pow`: Θ(log log n)
- If the loop update function uses `*` or `/`: Θ(log n)
- If the loop update function uses `+` or `-`: Θ(n).

### Recusion

- For more than 1 recusive call

---

### Nested loops: multiply order of growth of each loop.

### Subsequent loops: Add order of growth of each loopa and take highest one.

# Best, Average & worst case.

- Best case Ex: if code has (if len == 0; return), and if input is 0, then best case.
- Worst case Ex: if code has for loop than runs n times, and input size is n, then worst case.
- Average case Ex: Some middle scenario.

- For asymtotic analysis, we always consider `Worst case` scenario (i.e. MAX time taken by algorithm).

# Asymptotic Notation

- This are the `mathematical notation` to represent order of growth of mathematical function (algorithm).
- `Big O (O)`: Upper bound → **at most / maximum** : Exact or upper (but as Θ is exact, we generally use upper).
- `Theta (Θ)`: Tight bound → **exact growth rate** : Exact.
- `Omega (Ω)`: Lower bound → **at least / minimum** : Exact or lower (but as Θ is exact, we generally use lower).

```java
// linear search
int search (int arr[], int n, int x) {
    for (int i=0; i<n; i++) {
        if (arr[i] == x) {
            return i;
        }
    }
    return -1;
}
```

- For above algo:

| Notation | Complexity | Simple Meaning                                                              |
| -------- | ---------- | --------------------------------------------------------------------------- |
| Big O    | `O(n)`     | At most `n` → worst case (it will take linear or less than linear time)     |
| Theta    | `Θ(n)`     | Grows linearly → tight bound                                                |
| Omega    | `Ω(1)`     | At least `1` → best case (it will take constant or more than constant time) |

---

<br>

# Recursion order of growth

1. Write the `recurrence relation` for the the recursive code/algorithm.
2. Solve the `recurrence relation`.
3. Repesent the `recurrence relation` using asymptotic notation.

### Method 1: Recursion tree

TIME COMPLEXITY = TOTAL WORK DONE `TOGETHER` AT EACH LEVEL (sum of work done at each level).

NOTE: LEVEL STARTS FROM 0 NOT 1.

- Because level 0 represents the original function call—the starting point of the recursion tree.
- So total levels are always `k + 1`.

```java
static void mystery(int n) {
    if (n <= 0) {
        return;
    }

    System.out.println(n);

    mystery(n / 2);
    mystery(n / 2);
}
```

1. Draw the tree of recusive function calls.

```
Recursive function: T(n)=2T(n/2)+c

                    f(n)
                 /         \
              f(n/2)         f(n/2)
             /      \       /        \
           f(n/4)  f(n/4)   f(n/4)  f(n/4)
          / \    / \   / \   / \      / \
         ....    ...   ...   ....
         / \  ...   ....   .....     .... / \
    f(0)  f(0)                          f(0)  f(0)
```

2. Create a table of `level`, `Function argument`, `Number of calls` & `Work per call` and `Total work` per layer:

| Level    | Argument                      |                Calls | Work per call |                                         Total work |
| -------- | ----------------------------- | -------------------: | ------------: | -------------------------------------------------: |
| 0        | <i>n</i>                      |                    1 |          O(1) |                                       1 × O(1) = 1 |
| 1        | <i>n</i>/2                    |                    2 |          O(1) |                                       2 × O(1) = 2 |
| 2        | <i>n</i>/2<sup>2</sup>        |                    4 |          O(1) |                                       4 × O(1) = 4 |
| 3        | <i>n</i>/2<sup>3</sup>        |                    8 |          O(1) |                                       8 × O(1) = 8 |
| ⋮        | ⋮                             |                    ⋮ |             ⋮ |                                                  ⋮ |
| <i>k</i> | <i>n</i>/2<sup><i>k</i></sup> | 2<sup><i>k</i></sup> |          O(1) | 2<sup><i>k</i></sup> × O(1) = 2<sup><i>k</i></sup> |

TIME COMPLEXITY = TOTAL WORK DONE `TOGETHER` AT EACH LEVEL (sum of work done at each level).

TIME COMPLEXITY = 1 + 2 + 4 + 8 + .... + 2<sup><i>k</i></sup>

To solve above we need value of k.

3. Calculate value of k in terms on n.
   - Find the last value that can be function argument based of base case of recursion.
   - if (n <= 0) return;
   - so f(0) = f(n / 2<sup>k</sup>)
   - i.e. n / 2<sup>k</sup> = 0
   - so n=0. (This does not gives us value of k, so instead of n / 2<sup>k</sup> = 0, we assume n / 2<sup>k</sup> = 1).
   - so f(1) = f(n / 2<sup>k</sup>)
   - i.e. n / 2<sup>k</sup> = 1
   - 2<sup>k</sup> = n
   - Take log: k = log<sub>2</sub> n

4. TIME COMPLEXITY = 1 + 2 + 4 + 8 + .... + 2<sup><i>k</i></sup>
   - so 2<sup>k</sup> = 2<sup>log<sub>2</sub> n</sup> = n
   - 1 + 2 + 4 + 8 + .... + n
   - 2n -1

Time complexity = O(2n-1).

Time complexity = O(n).

<br>

# Example 2 (with for loop):

```java
static void mystery(int n) {
    if (n <= 0) {
        return;
    }

    for (int =0; i<n; i++) {
    System.out.println(n);
    }

    mystery(n / 2);
    mystery(n / 2);
}
```

| Level    | Argument                      |                Calls |                 Work per call |                                        Total work |
| -------- | ----------------------------- | -------------------: | ----------------------------: | ------------------------------------------------: |
| 0        | <i>n</i>                      |                    1 |                             n |                                         1 × n = n |
| 1        | <i>n</i>/2                    |                    2 |                           n/2 |                                       2 × n/2 = n |
| 2        | <i>n</i>/2<sup>2</sup>        |                    4 |                           n/4 |                                      4 × n/ 4 = n |
| 3        | <i>n</i>/2<sup>3</sup>        |                    8 |                           n/8 |                                       8 × n/8 = n |
| ⋮        | ⋮                             |                    ⋮ |                             ⋮ |                                                 ⋮ |
| <i>k</i> | <i>n</i>/2<sup><i>k</i></sup> | 2<sup><i>k</i></sup> | <i>n</i>/2<sup><i>k</i></sup> | 2<sup><i>k</i></sup> × n/2<sup><i>k</i></sup> = n |

TIME COMPLEXITY = TOTAL WORK DONE `TOGETHER` AT EACH LEVEL (sum of work done at each level).

TIME COMPLEXITY = n + n + n + n + .... + n

TIME COMPLEXITY = Total layers \* n.

TIME COMPLEXITY = k \* n

Calculate value of k in terms on n.

- Find the last value that can be function argument based of base case of recursion.
- if (n <= 0) return;
- so f(0) = f(n / 2<sup>k</sup>)
- i.e. n / 2<sup>k</sup> = 0
- so n=0. (This does not gives us value of k, so instead of n / 2<sup>k</sup> = 0, we assume n / 2<sup>k</sup> = 1).
- so f(1) = f(n / 2<sup>k</sup>)
- i.e. n / 2<sup>k</sup> = 1
- 2<sup>k</sup> = n
- Take log: k = log<sub>2</sub> n

TIME COMPLEXITY = k \* n

TIME COMPLEXITY = logn \* n = n log n.

<br>

# Example 3:

## T(n) = 2T(n - 1) + c

```java
static void mystery(int n) {
    if (n <= 0) {
        return;
    }

    // Constant work
    System.out.println(n);

    mystery(n - 1);
    mystery(n - 1);
}

```

| Level    | Argument   |                Calls | Work per call |                                        Total work |
| -------- | ---------- | -------------------: | ------------: | ------------------------------------------------: |
| 0        | <i>n</i>   |                    1 |             c |                                         1 × c = c |
| 1        | <i>n</i>-1 |                    2 |             c |                                         2 × c = c |
| 2        | <i>n</i>-2 |                    4 |             c |                                         4 × c = c |
| 3        | <i>n</i>-3 |                    8 |             c |                                         8 × c = c |
| ⋮        | ⋮          |                    ⋮ |             ⋮ |                                                 ⋮ |
| <i>k</i> | <i>n</i>-k | 2<sup><i>k</i></sup> |             c | 2<sup><i>k</i></sup> × c = 2<sup><i>k</i></sup> c |

TIME COMPLEXITY = TOTAL WORK DONE `TOGETHER` AT EACH LEVEL (sum of work done at each level).

TIME COMPLEXITY = c + 2c + 4c + 8c + .... + 2<sup>k</sup>c

To solve above we need value of k.

3. Calculate value of k in terms on n.
   - Find the last value that can be function argument based of base case of recursion.
   - if (n <= 0) return;
   - so f(0) = f(n-k)
   - i.e. n-k = 0
   - so n=k.

4. TIME COMPLEXITY = (1 + 2 + 4 + 8 + .... + 2<sup><i>k</i></sup>)\*c
   - so 2<sup>k</sup> = 2<sup>n</sup>
   - 1 + 2 + 4 + 8 + .... + 2<sup>n</sup>
   - 2<sup>n+1</sup> -1

Time complexity = O(2<sup>n</sup>).

<br>

# Example 4:

### Irregualar cases:

```java
static void mystery(int n) {
    if (n <= 0) {
        return;
    }

    for (int =0; i<n; i++) {
    System.out.println(n);
    }

    mystery(n / 2);
    mystery(n / 4);
}
```

- Here the tree will be irregular i.e. n/4 side will end first than n/2.

```
Recursive function: T(n)= T(n/2) + T(n/4) + cn

                    f(n)
                 /         \
              f(n/2)         f(n/4)
             /      \       /        \
           f(n/4)  f(n/4)   f(n/8)  f(n/8)
          / \    / \   / \    ...     / \
         ....    ...   ...          f(0)  f(0)
         / \  ...   ....
    f(0)  f(0)
```

> [!NOTE]
> In this case we assume the longer case(n/2) height as the height of tree.
> i.e. k = height of longest n/2 branch.

| Level    | Argument                                           |                Calls |                        Work per call | Total work |
| -------- | -------------------------------------------------- | -------------------: | -----------------------------------: | ---------: |
| 0        | <i>n</i>                                           |                    1 | here work per each call is different |          n |
| 1        | <i>n</i>/2 & <i>n</i>/4                            |                    2 |                                      |       3n/4 |
| 2        | <i>n</i>/4 & <i>n</i>/8 & <i>n</i>/8 & <i>n</i>/16 |                    4 |                                      |       9n/8 |
| ⋮        | ⋮                                                  |                    ⋮ |                                    ⋮ |          ⋮ |
| <i>k</i> | <i>n</i>/2<sup><i>k</i></sup>                      | 2<sup><i>k</i></sup> |                                      |  somwthing |

TIME COMPLEXITY = TOTAL WORK DONE `TOGETHER` AT EACH LEVEL (sum of work done at each level).

TIME COMPLEXITY = n + 3n/4 + 9n/8 + ........

To solve above we need value of k.

3. Calculate value of k in terms on n.
   - k is the depth of longest branch.
   - As above examples k = log<sub>2</sub> n

> [!IMPORTANT]
> Here you can find a patter for work done per layer and put value of k there but solving that equation will be difficult.
>
> So we consider the work done in last layer as `infinty`.

### Total work done = $n + \frac{3n}{4} + \frac{9n}{16} + \cdots$

- First term: a = n
- Common ratio: $r = \frac{3}{4}$

Since $|r| < 1$, the `infinite sum` is

$S_\infty = \frac{a}{1-r}$

$S_\infty = \frac{n}{1-\frac{3}{4}}$

$= \frac{n}{\frac{1}{4}}$

$= 4n$

Time complexity: n.

<br>

> [!NOTE]
> In such irregular cases calculating exact bound is difficult, so we calculate upper bound.

<br>

### Method 2 (Substitution method):

ref:

- https://www.youtube.com/watch?v=63422umKubg&list=PLBlnK6fEyqRhLdzzJADYp1o8O-qlY6pv_
- https://www.youtube.com/watch?v=N8ue8pSmnKk&list=PLBlnK6fEyqRhLdzzJADYp1o8O-qlY6pv_&index=2
