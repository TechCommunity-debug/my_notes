# Space complexity

- Order of growth of `memory/RAM` space in terms of input size.

### Auxiliary space

- Variables created inside the algorithm.
- The extra/temoporary memory/space used by an algorithm, excluding the input data.

---

```java
public static int arrSum(int[] arr, int n) {
    int sum = 0;

    for (int i = 0; i < n; i++) {
        sum = sum + arr[i];
    }

    return sum;
}
```

- `Input space`: O(n) — the array passed to the function.
- `Auxiliary space`: O(1) — sum and i.

> [!NOTE]
> Space complexity usually asked in algorithms: `auxiliary space`.

---

<br>

## Recursion

> [!Important]
> Recursion reqires extra space to store `function calls` in `function call stack`.

- If there is no extra space then, generally spcae complexity of recusiove algorith is height of the recursixe tree.

> [!Warning]
> If a recursion function has more than one recursive function call like in below function.
> Then it does not add both calls to the function call stack, instead first it will complete one call then pop it from stack then add next call.

```java
Public class Fibonacci {

    static int fib(int n) {
        // Base cases
        if (n == 0) {
            return 0;
        }
        if (n == 1) {
            return 1;
        }

        // Recursive calls
        return fib(n - 1) + fib(n - 2);
    }
```

- Space complexity = `Height of recursice tree` = O(n).

- Here frist it will finish fib(n - 1) call and then add fib(n - 2) to call stack.
