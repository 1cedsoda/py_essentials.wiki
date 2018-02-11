# simpleRandom
High-level implementations of the random package.
- random strings
- random RGB tuples
- random Hexcolor
- coinflip

# Importing
```python
from Py_essentials import simpleRandom as sr
```
# What does the advancedList.py contain?
- `randomString(digits, chars=string.ascii_uppercase, numbers=True, uppercase=False)`
- `randomRGB()`
- `randomHexColor()`
- `coinflip()`

## `randomString(digits, chars=string.ascii_uppercase, numbers=True, uppercase=False)`
This function let you generate random strings.
The parameters:
- `digits` (int) set the lenght of the string.
- `chars` (string) contains the available letters. Defaultly are uppercased ascii letters.
- `numbers` (bool) if numbers should be included in the generated string. They could also be inside of `chars`.
- `uppercase` (bool) if this is `True` the letters will be uppercased.
```python
print(sr.randomString(4))  # "le4o"
print(sr.randomString(2, "abcd"))  # "ca"
print(sr.randomString(5, numbers=False))  # "wpevn"
print(sr.randomString(8, "abcdef", True, True))  # "1EF67CC2"
```


## `randomRGB()`
Returna a random RGB tuple.
```python
# Example:
(176, 23, 59)
```

## `randomHexColor()`
Returnas a random Hex/HTML color string.
```python
# Example:
"#ef5c76"
```

## `coinflip()`
Retuns `True` or `False`.
For a quick randomized decision in if-loops.
```python
# Example
if sr.coinflip():
    print("A")
else:
    print("B")
```






