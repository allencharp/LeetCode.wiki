About catalan number, [here](https://en.wikipedia.org/wiki/Catalan_number) is the explanation.

For the python code it will be as:

```python
def catalan_number(n):
    nm = dm = 1
    for k in range(2, n+1):
      nm, dm = ( nm*(n+k), dm*k )
    return nm/dm
```