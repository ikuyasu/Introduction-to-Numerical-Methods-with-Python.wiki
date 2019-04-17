## Run Python shell with the script file loaded on Terminal

```console
$python -i filename.py
```

## Triple greater-than sign (>>>)
The three greater-than sign is the prompt of the next command in the python shell. 

## Reload the Script in REPL
```python
from filename import *
```

## Print Formatting for Numbers
Suppose we have a price variable which is a float, and you want to truncate to two
decimal places.

```python
formatted = "${.2f}" % price   # price = 2.80000000012
print(formatted)
>$2.80
```
