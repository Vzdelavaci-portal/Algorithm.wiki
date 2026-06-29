# 📈 Big O Notation

Big O Notation is a mathematical way to describe how the performance of an algorithm changes as the amount of input data grows.

It helps developers compare algorithms based on their efficiency rather than the speed of a specific computer.

---

## 💡 Why Do We Need Big O?

Imagine two algorithms that both solve the same problem.

One algorithm finishes in **1 second**.

The other finishes in **2 seconds**.

Does that automatically mean the first one is better?

Not necessarily.

The answer depends on how both algorithms behave when the amount of data becomes much larger.

Big O allows us to predict that behavior.

---

## 📊 Example

Imagine searching for a name.

### Small list

```
20 names
```

Both algorithms will appear fast.

---

### Large database

```
20,000,000 names
```

Now the difference becomes significant.

One algorithm might need to check almost every record.

Another might find the result in only a few dozen steps.

---

## 📈 Common Time Complexities

| Big O | Name | Performance |
|-------|------|-------------|
| **O(1)** | Constant | Excellent ⭐⭐⭐⭐⭐ |
| **O(log n)** | Logarithmic | Excellent ⭐⭐⭐⭐⭐ |
| **O(n)** | Linear | Good ⭐⭐⭐⭐ |
| **O(n log n)** | Linearithmic | Very Good ⭐⭐⭐⭐ |
| **O(n²)** | Quadratic | Acceptable for small datasets ⭐⭐⭐ |
| **O(n³)** | Cubic | Slow ⭐⭐ |
| **O(2ⁿ)** | Exponential | Very Slow ⭐ |
| **O(n!)** | Factorial | Extremely Slow 🚫 |

---

## 📉 Visual Comparison

```
Input Size →

O(1)        ─────────────

O(log n)    ───────╮

O(n)        ───────────────╮

O(n log n)  ─────────────────────╮

O(n²)       ───────────────────────────────╮

O(2ⁿ)       ─────────────────────────────────────────────────────

```

As the input grows, inefficient algorithms become dramatically slower.

---

## 🧠 Understanding the Most Common Complexities

### O(1) — Constant Time

The execution time never changes.

Example:

- Accessing an array element by index.

---

### O(log n) — Logarithmic Time

The problem size is repeatedly divided.

Example:

- Binary Search.

---

### O(n) — Linear Time

Every element is processed once.

Example:

- Linear Search.

---

### O(n log n) — Linearithmic Time

Common in efficient sorting algorithms.

Examples:

- Merge Sort
- Heap Sort
- Quick Sort (average case)

---

### O(n²) — Quadratic Time

Every element is compared with many others.

Examples:

- Bubble Sort
- Selection Sort
- Insertion Sort (worst case)

---

### O(2ⁿ)

The number of operations doubles with each additional input.

Usually found in brute-force recursive solutions.

---

### O(n!)

Extremely inefficient.

Typically appears when generating every possible permutation.

---

## ⚠️ Important

Big O describes how an algorithm **scales**.

It does **not** measure the exact execution time.

Two O(n) algorithms may still have different real-world performance.

---

## 💡 Did You Know?

Algorithms with a better Big O complexity can process datasets containing millions of records while slower algorithms may become impractical after only a few thousand.

---

## 🚀 What's Next?

Now that you understand Big O Notation, let's look at how we measure the running time of algorithms in more detail.

➡️ Continue with [[Time Complexity]]

---

⬅️ Previous: [[What is an Algorithm?]]

➡️ Next: [[Time Complexity]]