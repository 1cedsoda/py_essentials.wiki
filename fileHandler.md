# fileHandler
Functions to simplify dealing with files.
  - reading files
  - reading json files
  - reading single lines from one file
  - writing files
  - writing json files
  - writing single lines
  - delete files
  - create files

# What is fileHandler for?
Filehandler let you easily write, edit and read files.
The special thing about is the functionality, to write, edit and read single lines of a file.

# Importing
```python
from py_essentials import fileHandler as fh
```
# What does the fileHandler.py contain?
- `read(filename, line=False)`
- `readjson(filename)`
- `write(filename, line, text)`
- `writejson(filename, data)`
- `getLines(filename)`
- `delete(filename)`
- `create(filename, data=False)`

# `read(filename, line=False)`
Simply returns the content of a file. The filename is the path to the file.
If `line` in an intenger it returns the related line without `\n` at the end of the string.
If `line` equals `False` the output is a list. Every entry is one line. to remove the `\n` at the end of each entry you have to apply the `.rstrip()` function manually.
