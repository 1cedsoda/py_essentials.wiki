Contains a class called List. It's a [wrapperclass](https://en.wikipedia.org/wiki/Primitive_wrapper_class) for normal lists.
  - relative Indexing
  - endless Indexing
  - endless negative Indexing
  - randomization
  - random poping
  - mirroring

The most special things about the advanced List is the relative Indexing.
This means that you can specify where the zero point of indexing should be.
It's also possible to get the values of indexes, which are higher than the actual amount of entries in the list.
This works also with negative indexes. So you could imagine it as a kind of loop so you won't ever get an IndexError, when you are using integers.

# Importing
```python
from py_essetials import advancedList as al
```

# What does the advancedList.py contain?
  - class List
    - `randomize(apply=True)`
    - `poprandom(apply=True)`
    - `mirror(apply=True)`

## Create an List Object
The Object contains a variable called `core` wich is the list that is wrapped. Everything of the functionality is built arount it.
```python
# Method 1
advList = al.List()  # create the Object
advList.core = [1,2,3,4]  # set the variable

# Method 2
advList = al.List([1,2,3,4])  # create the Object and set the variable
```

## Indexing
The indexing is pretty similar to a normal string or list.
The first entry has the index 0. You can use slices.
```python
advList[0]  # 1
advList[1]  # 2
advList[0:2] # [1,2,3]
advList[0:6] # [1,2,3,4,1,2,3] Indexes are endless
advList[-1]  # 4
advList[-2:2]  # [3,4,1,2,3]
```
The realative index is setting the zero index of the list.
```python
advList[0, 0]  # 1
advList[0, 1]  # 2
advList[0, 2]  # 3
advList[0, -1]  # 4
advList[1, -1]  # 1
```
## `randomize(applychanges=True)`
This function shuffles the `core` variable and returns it.
If `applychanges` is `True` the `core` list will change to the new shuffled version.
If it is `False` the `core` doesn't change
```python
print(advList)  # [1,2,3,4]

print(advList.randomize(False))  # [2,3,4,1]
print(advList)  # [1,2,3,4]

print(advList.randomize())  # [2,3,1,4]
print(advList)  # [2,3,1,4]
```
## `poprandom(applychanges=True)`
This function pops a random value and returns it.
If `applychanges` is `True` the `core` list will change to the new version.
If it is `False` the `core` doesn't change
```python
print(advList)  # [1,2,3,4]

print(advList.poprandom(False))  # [1,2,4]
print(advList)  # [1,2,3,4]

print(advList.poprandom())  # [1,2,3]
print(advList)  # [1,2,3]
```
## `mirror(applychanges=True)`
This function mirrors the `core` variable and returns it.
If `applychanges` is `True` the `core` list will change to the new mirrored version.
If it is `False` the `core` doesn't change
```python
print(advList)  # [1,2,3,4]

print(advList.mirror(False))  # [4,3,2,1]
print(advList)  # [1,2,3,4]

print(advList.mirror())  # [4,3,2,1]
print(advList)  # [4,3,2,1]
```

# Examples
[advancedList-example1.py](https://github.com/phyyyl/py_essentials/blob/master/examples/advancedList-example1.py)




