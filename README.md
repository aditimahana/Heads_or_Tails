# Heads or Tails 🪙

This project shows **two ways of getting Heads or Tails in Python** using the `random` module.

## Method 1

The first method generates a random number from **1 to 10**.

```python
import random

integer = random.randint(1, 10)

if integer % 2 == 0:
    print("Heads")
else:
    print("Tails")
```

If the number is **even**, it prints `Heads`.

If the number is **odd**, it prints `Tails`.

The `%` operator is used to check whether the number is even or odd.

---

## Method 2

The second method generates either **0 or 1**.

```python
import random

heads_or_tails = random.randint(0, 1)

if heads_or_tails == 0:
    print("Heads")
else:
    print("Tails")
```

If the random number is `0`, it prints `Heads`.

If the random number is `1`, it prints `Tails`.

---

## Which Method Is Better?

Both methods work, but **Method 2 is simpler for a coin flip** because there are only two possible results:

* `0` → Heads
* `1` → Tails

Method 1 is useful for learning about **random numbers, even and odd numbers, and the modulo operator**.

## What I Learned

* How to use Python's `random` module
* How to generate random integers with `random.randint()`
* How to use `if` and `else`
* How the modulo `%` operator works
* Two different ways to simulate Heads or Tails

## 🪙 Conclusion

**These are two ways of getting Heads or Tails in Python!**
