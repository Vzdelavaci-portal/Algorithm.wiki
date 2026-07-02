# ⏱️ Time Complexity

Time Complexity describes how the execution time of an algorithm changes as the size of the input increases.

Rather than measuring the exact number of seconds, it focuses on how the number of operations grows when more data is processed.

Time Complexity is commonly expressed using **Big O Notation**.

---

## 💡 Why Is Time Complexity Important?

Imagine sorting:

- 📄 10 numbers
- 📚 1,000 numbers
- 🗄️ 1,000,000 numbers

A simple algorithm might work perfectly for small datasets but become extremely slow when processing millions of values.

Understanding Time Complexity helps developers choose algorithms that remain efficient as data grows.

---

## 📊 Example

Suppose you want to find the largest number in a list.

### Algorithm A

Checks every number once.

```
10 elements  → 10 comparisons
100 elements → 100 comparisons
1000 elements → 1000 comparisons
```

Time Complexity:

```
O(n)
```

---

### Algorithm B

Compares every number with every other number.

```
10 elements → 100 comparisons
100 elements → 10,000 comparisons
1000 elements → 1,000,000 comparisons
```

Time Complexity:

```
O(n²)
```

Even though both algorithms solve the same problem, one becomes dramatically slower as the input grows.

---

## 📈 Common Time Complexities

| Complexity | Description | Typical Example |
|------------|-------------|-----------------|
| O(1) | Constant | Accessing an array element |
| O(log n) | Logarithmic | Binary Search |
| O(n) | Linear | Linear Search |
| O(n log n) | Linearithmic | Merge Sort |
| O(n²) | Quadratic | Bubble Sort |
| O(n³) | Cubic | Matrix operations |
| O(2ⁿ) | Exponential | Recursive brute-force |
| O(n!) | Factorial | Permutations |

---

## ⚡ Best, Average and Worst Case

Algorithms can behave differently depending on the input.

### Best Case

The algorithm performs as efficiently as possible.

Example:

Binary Search finds the target on the first comparison.

---

### Average Case

The expected performance for typical input.

This is usually the most useful measure.

---

### Worst Case

The slowest possible execution.

Worst-case complexity is commonly used when comparing algorithms because it guarantees a maximum running time.

---

## 🎯 Real-World Example

Imagine looking for a person's name.

### Linear Search

You check every name one by one.

```
Alice
Bob
Charlie
David
Emma
...
```

Worst case:

You examine every entry.

```
O(n)
```

---

### Binary Search

If the list is sorted, you repeatedly divide it into halves.

```
Middle

↓

Left or Right

↓

Middle

↓

Repeat
```

Time Complexity:

```
O(log n)
```

For very large datasets, Binary Search is significantly faster.

---

## ⚠️ Time Complexity Is Not Runtime

Two algorithms may both have:

```
O(n)
```

but one may still be faster because:

- it performs fewer operations
- it uses optimized instructions
- it has better cache performance

Time Complexity describes **growth**, not exact execution time.

---

## 💡 Did You Know?

Google Search, social media platforms, online banking systems, and modern databases all rely on highly optimized algorithms because even saving a few milliseconds can make a huge difference when processing billions of requests every day.

---

## 📚 Key Takeaways

- Time Complexity measures how work grows with input size.
- It is expressed using Big O Notation.
- Lower complexity generally means better scalability.
- Efficient algorithms become increasingly important as datasets grow.

---

## 🚀 What's Next?

Running time is only one part of an algorithm's efficiency.

The next important concept is understanding how much memory an algorithm requires.

➡️ Continue with [[Space Complexity]]

---

⬅️ Previous: [[Big O Notation]]

➡️ Next: [[Space Complexity]]