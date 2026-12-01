# For loops

It's very easy to do maths in a for loop with simple algebra style writing - try this:

```python
a = 1
for i in range(1000):  # this makes our for loop run 1000 times
  print(a)
  a = a * 2
  input()  # this means we have to press enter to get each term
```

> [!WARNING]
> We need that `input()` statement in the for loop! What happens if we don't have it?

## Challenge 1

Can you write a for loop that starts with 2 and squares the number with every step? so the output is:

```
2
4
16
256
.
.
.
```

<details>
  <summary>Click for hint!</summary>
  
  We need to start with `a = 2` instead of `a = 1`
  
  To square `a` in the for loop, we need to multiply `a` by itself e.g. `a * a`
  
</details>

<details>
  <summary>Click for answer!</summary>
  
  Try this code:
  
  ```python
a = 2
for i in range(1000):
    print(a)
    a = a * a
    input()
  ```
</details>

## more complex sequences

We can do more complex statements to make more complex sequences, like the fibonnacci sequence:

```
1
1
2
3
5
8
13
.
.
.
```

Try this code:

```python
a = 0
b = 1
for i in range(1000):
  print(b)
  old_a = a
  old_b = b
  a = old_b
  b = old_a + old_b
  input()
```

## Challenge 2


Can you use an if statement to only print even fibonnacci numbers, and instead print Skipped! when the number is odd?

If statements work like this:

```python
if a > 10:
  print(a)  # this code will execute when a is more than 10
else:
  print("Skipped!")  # this line will execute when a is 10 or less
```

<details>
  <summary>Click for hint!</summary>

  Checking if a is even is tricky - the easiest way is with the statement `if a % 2 == 0:`

  `%` here is the remainder operator - this says "if the remainder when a is divided by 2 is 0:"

</details>

<details>
  <summary>Click for answer!</summary>

  Try this code:

```python
a = 0
b = 1
for i in range(1000):
    if b % 2 == 0:
        print(b)
    else:
        print("skipped")
    old_a = a
    old_b = b
    a = old_b
    b = old_a + old_b
    input()
```
</details>
