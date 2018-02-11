# prettyPrinting
This submodule let you print colored text and more.

# Importing
```python
from Py_essentials import prettyPrinting as pp
```

## `effect(effect)`
Execute this before printing.
Available default effects:
- red
- blue
- darkblue
- cyan
- yellow
- purple
- green
- reset    # use this to reset the color
- bold
- reverse
After a print with effect, you can reset the effect with `effect("reset")`

```python
pp.effect("red")
print("This will be printed in red.
pp.effect("darkblue")
print("This will be printed in dark blue.")
pp.effect("reset")
print("This will be printed in the default color.")
```

## `effectXY(x, y)` 
Use this like `effect(effect)`. It's just more customizable.
A color code requires two integers. Choose them by yourself.

\[\033[**x**;**y**m\]

X and Y are getting replaced.

[More](https://wiki.ubuntuusers.de/Bash/Prompt/) about bash colorcodes.

## `clean()`
This method will print 100 clean lines.
