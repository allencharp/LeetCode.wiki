About catalan numbers, [here](https://en.wikipedia.org/wiki/Catalan_number) is the explanation.

![](https://upload.wikimedia.org/math/f/5/2/f526579b240d6912f8e5ac2068448d98.png)

The array of the number is: 1, 1, 2, 5, 14, 42, 132, 429, 1430, 4862, 16796, 58786....

For the python code it will be as:

```python
def catnumber(n):
  ans = 1.0
  for k in range(2,n+1):
     ans = ans *(n+k)/k
  return ans
```

There are many counting problems in combinatorics whose solution is given by catalan numbers.

Image, the possibility of push or pop an array of number into a stack. Or, add the parentheses to get the possible results

[UniqueBinarySearchTrees]
(https://github.com/allencharp/LeetCode/blob/master/UniqueBinarySearchTrees.py)

[DifferentWaystoAddParentheses](https://github.com/allencharp/LeetCode/blob/master/DifferentWaystoAddParentheses.py)