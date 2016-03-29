About catalan number, [here](https://en.wikipedia.org/wiki/Catalan_number) is the explanation.

![](https://upload.wikimedia.org/math/f/5/2/f526579b240d6912f8e5ac2068448d98.png)

The array of the number is: 1, 1, 2, 5, 14, 42, 132, 429, 1430, 4862, 16796, 58786, 

For the python code it will be as:

```python
def catalan_number(n):
    nm = dm = 1
    for k in range(2, n+1):
      nm, dm = ( nm*(n+k), dm*k )
    return nm/dm
```