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

### parameter: `filename`
This parameter is the path to a file as a string.

## `read(filename, line=False)`
Simply returns the content of a file. If `line` in an intenger it returns the related line without `\n` at the end of the string.
If `line` equals `False` the output is a list. Every entry is one line. to remove the `\n` at the end of each entry you have to apply the `.rstrip()` function manually.

## `readjson(filename)`
The `filename` is the path to the file. The output is a single string. To interprete this string you have to use the `json` package. The function to convert the string into a jsonstring you have to use `json.loads(string)`

## `write(filename, line, text)`
With this function you can write/edit single lines in a file. The `line` specifies the line to write the `text` into.

## `writejson(filename, data)`
This function writes json data into a file. The `json.loads(data)` have to be applied before.

## `getLines(filename)`
This function simply returns teh amount of lines in a file as an intenger.

## `delete(filename)`
Delete a file.

## `create(filename, data=False)`
Creates a file without content.

